# Proxy-record: Lightweight reactive Proxy-based state for TypeScript.

Plain objects wrapper with automatic change tracking, nested reactivity, and parent–child update propagation.
Managing nested objects in JavaScript is messy: shallow copies, stale references, manual event wiring, and too much boilerplate. Proxy-record allows to manage complex MUTABLE state easily.

At its core, a Record is just a plain JavaScript object wrapped in a lightweight Proxy.
It was created to fulfill the following goals:

✅ Automatic Change Tracking: Any mutation instantly schedules an update notification. No manual event emitters. No diffing.

✅ Nested Reactivity: Objects and arrays inside your record become reactive automatically. Accessing a child record transparently creates a proxy that "remembers" its parent.

✅ Parent-Child Propagation: When a child updates, notifications bubble all the way up through the parent chain, ensuring consistent state awareness.

✅ Memory-Safe by Desig: Parent links are stored as WeakRefs, so you never leak memory from retained object graphs.

✅ Granular Subscriptions: Subscribe to updates with onDidUpdate(record, listener). Listeners are scoped and garbage-collected with their records.

✅ Optimized Dispatch: Updates are batched and delivered in a microtask, preventing redundant renders and improving performance.

# 🚀 Example

```js
import { record, onDidUpdate } from "proxy-record";

const state = record({
  user: { name: "Alice", age: 30 },
  todos: [{ title: "Write docs", done: false }],
});

onDidUpdate(state, (updated) => {
  console.log("State changed!", updated);
});

state.user.name = "Bob";
// -> Listener fires automatically
```

# 🚀 Installation
```bash
npm install proxy-record
```

# 🧩 API

```js
record<T>(value: T): RecordOf<T>
```

Wraps a plain object into a reactive record. If the object is already a record, it returns it unchanged.
If the object is nested, each nested access from the proxied object will be wrapped in its own proxy as well.
All the operations are ad-hoc.

```js
onDidUpdate<T>(record: RecordOf<T>, listener: (record: RecordOf<T>) => void): () => void
```

Registers a listener for record updates. Returns an `unsubscribe` function.
