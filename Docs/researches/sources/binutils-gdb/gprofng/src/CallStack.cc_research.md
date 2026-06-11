# Research: sources/binutils-gdb/gprofng/src/CallStack.cc

Source group: `group-000463-135b0c11daa7`
Grouped report: `Docs/researches/groups/group-000463-135b0c11daa7_research.md`

## `sources/binutils-gdb/gprofng/src/CallStack.cc`
- Purpose: constructs canonicalized call-stack DAG nodes from resolved frame packets, including native, Java, and OpenMP user/expert stacks.
- Important symbols/config:
  - `Descendants` maintains sorted child arrays with small-buffer optimization.
  - `CallStackP` is the concrete implementation behind `CallStack::getInstance()`.
  - `add_stack()` canonicalizes a `Vector<Histable*>` into shared `CallStackNode`s, memoized by `CacheMap<uint64_t, CallStackNode*>`.
  - `add_stack_java()` / `add_stack_java_epilogue()` merge Java frames with matching JNI/native frames and set `PROP_USTACK`/`PROP_XSTACK`/`PROP_JTHREAD`.
  - `adjustEvent()` applies ABS/HWC correction logic to leaf PCs and event addresses.
- Dependencies/integration:
  - Deeply tied to `Experiment`, `DataDescriptor`, `FramePacket`, `DbeInstr`, `Function`, `Module`, `LoadObject`, `DbeSession`, and numerous `PROP_*` fields.
  - Uses `CacheMap` for fast stack reuse and `DbeLock` for coarse synchronization during node insertion.
- Integration role: analyzer-side consumer of collector frame packets; it transforms raw stacks into reusable graph structures that reports and archive pruning later walk.
- Risks:
  - Global debug counters (`total_calls_add_stack`, etc.) and stack cache behavior are not obviously thread-safe beyond node creation locking.
  - Stack hashing uses pointer values and size; collisions are checked structurally, but cache replacement is lossy because `CacheMap` itself is lossy.
  - OpenMP/JNI handling is full of special cases and state transitions, so regressions are likely when collector formats change.
- Study notes: read in this order: canonical stack insertion (`add_stack(Vector<...>)`), native frame-packet translation (`add_stack(DataDescriptor,...)`), then Java/OpenMP augmentation.
