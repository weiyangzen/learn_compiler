# Chunk Research: chunk_0ff8bb21b227_0014

Source: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`
Line range: 129708-142412

## Scope

This chunk begins mid-definition in libstdc++ deque iterator helpers, continues through large preprocessed portions of GCC 6.3.1 `<deque>`, `<vector>`, `<vector<bool>>`, and `<queue>`, then enters Mozilla headers for deferred finalization, `SegmentedVector`, `CycleCollectedJSContext`, and generated DOM prototype/constructor ID tables. It ends inside the generated `PrototypeTraits` specialization for `ScreenOrientation`, so the final trait body is incomplete in this chunk.

## APIs and Types

### `std::_Deque_iterator` helpers and `std::deque`

The first visible APIs are non-member operators and optimized algorithms for `_Deque_iterator`:

- Relational operators `<`, `>`, `<=`, `>=` compare by node pointer first, then current element pointer when both iterators are in the same node.
- Iterator difference computes a segmented distance using `_S_buffer_size()`, node distance, and per-node offsets.
- `operator+(ptrdiff_t, iterator)` delegates to iterator addition.
- Specialized `fill`, `copy`, `copy_backward`, `move`, and `move_backward` overloads operate directly over deque nodes.

`_Deque_base<_Tp, _Alloc>` owns the segmented storage map and allocator plumbing. Its visible state is `_M_impl`, a `_Deque_impl` with `_M_map`, `_M_map_size`, `_M_start`, and `_M_finish`. It allocates element nodes with `_M_allocate_node`, deallocates them with `_M_deallocate_node`, allocates the map through a rebound allocator, and exposes `_M_initialize_map`, `_M_create_nodes`, and `_M_destroy_nodes`.

`deque<_Tp, _Alloc>` exposes the standard public container API: constructors, assignment, iterators, capacity, element access, push/pop, emplace, insert, erase, resize, clear, swap, allocator access, and relational operators. Private/protected helpers include `_M_default_initialize`, `_M_fill_initialize`, `_M_range_initialize`, `_M_push_back_aux`, `_M_push_front_aux`, `_M_pop_back_aux`, `_M_pop_front_aux`, `_M_range_insert_aux`, `_M_insert_aux`, `_M_fill_insert`, `_M_default_append`, `_M_new_elements_at_front`, `_M_new_elements_at_back`, `_M_reserve_map_at_front/back`, `_M_reallocate_map`, `_M_replace_map`, and destruction helpers.

### `std::vector` and `std::vector<bool>`

`_Vector_base<_Tp, _Alloc>` manages contiguous allocation through `_Vector_impl`, whose state is `_M_start`, `_M_finish`, and `_M_end_of_storage`. It provides allocator access, `_M_allocate`, `_M_deallocate`, and `_M_create_storage`.

`vector<_Tp, _Alloc>` exposes the standard vector API: constructors, copy/move/initializer-list assignment, `assign`, iterators, size/capacity, `resize`, `reserve`, `shrink_to_fit`, indexing, `at`, `front`, `back`, `data`, `push_back`, `emplace_back`, `pop_back`, `emplace`, `insert`, `erase`, `swap`, and `clear`. Internal helpers cover dispatch between integral/count and iterator/range overloads, range initialization, fill/default initialization, range insertion, append, capacity growth via `_M_check_len`, erase-at-end, move assignment by allocator propagation/equality, and data pointer normalization.

The chunk also contains the specialized bit-vector support:

- `_Bit_reference` represents a proxy reference to one bit in an unsigned long word.
- `_Bit_iterator_base`, `_Bit_iterator`, and `_Bit_const_iterator` traverse bit positions.
- `_Bvector_base` and `vector<bool, _Alloc>` store packed bits using `_Bit_type` words and proxy references.
- `hash<std::vector<bool, _Alloc>>` is declared.

### `std::queue` and `std::priority_queue`

`queue<_Tp, _Sequence = deque<_Tp>>` is a container adaptor over protected member `c`. Public APIs include constructors, allocator-aware constructors, `empty`, `size`, `front`, `back`, `push`, `emplace`, `pop`, `swap`, relational operators, and `uses_allocator`.

`priority_queue<_Tp, _Sequence = vector<_Tp>, _Compare = less<...>>` stores protected `c` and `comp`. Constructors build heap state with `std::make_heap`; `push`/`emplace` append and `std::push_heap`; `pop` calls `std::pop_heap` then removes the last element. It exposes `empty`, `size`, `top`, `push`, `emplace`, `pop`, `swap`, and `uses_allocator`.

### Mozilla deferred finalization

`mozilla::DeferredFinalize` declares:

- `DeferredFinalizeAppendFunction`, returning an accumulated pointer list.
- `DeferredFinalizeFunction`, accepting a slice count and opaque data, returning completion status.
- `DeferredFinalize(DeferredFinalizeAppendFunction, DeferredFinalizeFunction, void*)`.
- `DeferredFinalize(nsISupports*)`.

These APIs are later used by `CycleCollectedJSContext` through similarly named member functions and a deferred-finalizer table.

### `mozilla::SegmentedVector`

`SegmentedVector<T, IdealSegmentSize, AllocPolicy>` is a linked-list-backed segmented container using `AllocPolicy`.

Visible nested types and APIs:

- `SegmentImpl<SegmentCapacity>` derives from `LinkedListElement`, stores `mLength`, and uses an aligned raw storage union for `T` elements.
- `Append` placement-news an element into a segment and increments `mLength`.
- `PopLast` destroys the last element and decrements `mLength`.
- `SegmentedVector::Append` allocates a new segment when the last segment is missing or full, inserts it into `mSegments`, and forwards construction.
- `InfallibleAppend` wraps `Append` and release-asserts success.
- `Clear` pops all segments, calls each segment destructor, and frees memory.
- `GetLast`, `PopLast`, and `PopLastN` operate on the tail segment(s).
- `IterImpl` walks segment by segment with `Done`, `Get`, and `Next`.
- `SizeOfExcludingThis` and `SizeOfIncludingThis` report allocation sizes via `MallocSizeOf`.

State is a single `mozilla::LinkedList<Segment> mSegments`; segment storage owns constructed `T` objects manually.

### Cycle collection / JS context integration

Forward declarations include `nsCycleCollectionNoteRootCallback`, `nsIException`, `nsIRunnable`, `nsThread`, `nsWrapperCache`, and `js::Class`.

`JSGCThingParticipant` and `JSZoneParticipant` derive from `nsCycleCollectionParticipant`. They override root/unlink/unroot/delete methods as no-ops in this preprocessed output, declare `TraverseNative`, and return class names.

`CycleCollectorResults` is a small stats struct with `Init()` setting GC/CC flags and counters: forced GC, merged zones, manual trigger, visited/freed refcounted and GCed counts, freed JS zones, and slice count.

`CycleCollectedJSContext` is the main API-heavy class in this chunk. It declares:

- Protected construction/destruction and `Initialize`.
- Size accounting and unmarking helpers.
- Virtual extension hooks for additional native roots, gray roots, GC callbacks, OOM callbacks, and large allocation failure callbacks.
- Promise microtask queues using `std::queue<nsCOMPtr<nsIRunnable>>`.
- GC description/traversal helpers for JS things, zones, native roots, and child references.
- Static callbacks for tracing, GC, nursery collection, OOM, context operations, incumbent globals, promise job enqueueing, and promise rejection tracking.
- Stable/metastable state processing APIs.
- `DeferredFinalizeType` and `FinalizeDeferredThings`.
- `OOMState` with `OK`, `Reporting`, `Reported`, and `Recovered`.
- JS holder registration/removal, pending exception APIs, queue accessors, GC/zone participant accessors, root traversal, gray-bit validation, forced garbage collection, nursery wrapper tracking, deferred finalization, heap dumping, and task/microtask lifecycle hooks.
- Pure virtual hooks `PrepareForForgetSkippable`, `BeginCycleCollectionCallback`, `EndCycleCollectionCallback`, and `DispatchDeferredDeletion`.
- `AutoDisableMicroTaskCheckpoint`, an RAII helper that toggles the context microtask-checkpoint-disabled flag.
- Public `mUncaughtRejections`, `mConsumedRejections`, and `mUncaughtRejectionObservers`.

Private state includes participant singletons, `JSContext*`, previous GC callbacks, a hashtable of JS holders, `DeferredFinalizerTable`, pending exception, owning thread, stable/metastable event arrays, recursion and stable-state flags, OOM states, two `SegmentedVector` nursery object collections, zones waiting for GC, and an `EnvironmentPreparer` implementing `js::ScriptEnvironmentPreparer`.

Free functions include `TraceScriptHolder`, `AddToCCKind`, and `GetBuildId`. `AddToCCKind` returns true for JS trace kinds Object, Script, Scope, and RegExpShared.

### DOM generated prototype metadata

The chunk includes generated namespace blocks for:

- `mozilla::dom::prototypes::id::ID`, an enum of prototype IDs beginning at `_ID_Start = 0` and ending with `_ID_Count`.
- `mozilla::dom::constructors::id::ID`, an enum beginning at `prototypes::id::_ID_Count`.
- `mozilla::dom::namedpropertiesobjects::id::ID`, beginning at `constructors::id::_ID_Count` and currently containing `Window`.
- `typedef id::ID ID` aliases in each namespace.
- Static assertions that prototype IDs fit into `JSJitInfo::protoID` and inheritance depth fits into `JSJitInfo::depth`.
- `template <prototypes::ID PrototypeID> struct PrototypeTraits;` plus 577 visible explicit specializations from `ANGLE_instanced_arrays` through the opening of `ScreenOrientation`.

Each visible `PrototypeTraits` specialization contains only an enum constant `Depth`, mapping a prototype ID to its inheritance-chain depth. Depths range from zero for root-like interfaces and non-inheriting objects to higher values such as SVG text-related interfaces.

## Control Flow

The STL portions use normal container control flow with allocator-aware exception handling:

- Deque initialization loops over map nodes and constructs/fills elements node-by-node. Catch blocks destroy already-constructed ranges and rethrow.
- Deque push/emplace at either end uses a fast path when the current node has capacity and an auxiliary path when a new node or map slot is required.
- Deque middle insert/erase chooses whether to shift elements toward the front or back based on the position relative to half the size.
- Deque map reallocation either re-centers existing node pointers inside the existing map or allocates a larger map, copies node pointers, frees the old map, and updates iterator node pointers.
- Vector growth and insertion paths dispatch by iterator category, allocate new storage when needed, construct/move/copy elements, and clean up on exceptions.
- `priority_queue` maintains heap invariants by routing construction through `make_heap`, insertion through `push_heap`, and removal through `pop_heap`.

Mozilla-specific control flow:

- `SegmentedVector::Append` lazily allocates and links a segment only when needed; failed allocation returns false unless wrapped by `InfallibleAppend`.
- `SegmentedVector::Clear` and `PopLastN` repeatedly unlink segments, explicitly destroy contained objects, and free segment memory.
- `CycleCollectedJSContext` is mostly declarations in this chunk, but visible APIs indicate callback-driven control flow between SpiderMonkey GC hooks, cycle collector traversal, promise/microtask queues, stable-state queues, and deferred finalization.
- DOM prototype metadata is compile-time/static data: enum sequencing and template specialization lookup, not runtime algorithmic flow.

## State and Ownership

- Deque owns a map of node pointers plus segmented element nodes. Its iterators carry node and in-node cursor pointers, so state consistency depends on `_M_start`, `_M_finish`, and map/node allocation staying synchronized.
- Vector owns one contiguous allocation represented by start/finish/end-of-storage pointers.
- `vector<bool>` owns packed bit words and exposes proxy references rather than real `bool&`.
- `queue` and `priority_queue` own their underlying protected containers by value.
- `SegmentedVector` owns linked segments allocated through `AllocPolicy`; each segment owns manually constructed `T` values in raw aligned storage.
- `CycleCollectedJSContext` owns or references a large amount of GC and event state: JS context pointer, participant objects, persistent JS roots, XPCOM strong pointers, hashtables, stable/metastable event queues, promise microtask queues, OOM states, and nursery wrapper tracking vectors.
- DOM prototype and constructor IDs are ordered enum state consumed by generated binding code and JIT metadata.

## Dependencies

This chunk depends on earlier/later declarations for many types and helpers:

- libstdc++ allocator traits, iterator traits, uninitialized algorithms, heap algorithms, `initializer_list`, `reverse_iterator`, `move`, `forward`, exception helpers, and container helper traits.
- `_Deque_iterator` internals defined before the chunk start.
- Mozilla allocation and container primitives: `MallocAllocPolicy`, `InfallibleAllocPolicy`, `LinkedList`, `LinkedListElement`, `AlignedElem`, `AlignmentFinder`, forwarding helpers, `MallocSizeOf`, `nsTArray`, `nsDataHashtable`, `nsTHashtable`, `RefPtr`, `nsCOMPtr`, `already_AddRefed`, and hash key types.
- XPCOM and cycle collector types: `nsISupports`, `nsCycleCollectionParticipant`, `nsCycleCollectionTraversalCallback`, `nsCycleCollectionNoteRootCallback`, `nsScriptObjectTracer`, `nsresult`, and `nsIException`.
- SpiderMonkey types and callbacks: `JSRuntime`, `JSContext`, `JSTracer`, `JSObject`, `JSString`, `JS::GCCellPtr`, `JS::Zone`, `JS::TraceKind`, `JS::RootingContext`, `JS::PersistentRooted`, `JS::GCVector`, `JS::BuildIdCharVector`, GC callback types, handle types, and promise rejection state.
- DOM binding metadata: `JSJitInfo`, including `protoID` and `depth` fields.

## Risks and Bindgen-Relevant Notes

- The line range starts and ends mid-construct. The first visible code assumes `_Deque_iterator` was fully defined earlier; the final `PrototypeTraits<ScreenOrientation>` specialization is incomplete and must be merged with the following chunk for an exact body.
- Much of the chunk is preprocessed standard library implementation detail. Bindgen may parse many internal templates and private implementation structures unless allowlisting or opaque handling filters them.
- `std::vector<bool>` uses proxy references, packed word storage, and bit iterators; treating it like a normal contiguous `bool` vector would be incorrect.
- `SegmentedVector` uses manual placement construction/destruction in raw aligned storage. Any generated layout assumptions must account for the storage union, alignment assertion, and linked-list base class.
- `CycleCollectedJSContext` has many raw pointers and callback entry points crossing JS engine, XPCOM, and cycle collector ownership systems. The declarations alone do not encode lifetime rules.
- `AutoDisableMicroTaskCheckpoint` assumes `CycleCollectedJSContext::Get()` returns a valid context and restores a previous boolean state at destruction.
- `DeferredFinalizeFunction` and `DeferredFinalizeAppendFunction` use `void*` data and function-pointer keys. Type safety is external to this declaration.
- Generated DOM enum ordering is semantically important because constructor IDs start at prototype `_ID_Count`, and named-property object IDs start at constructor `_ID_Count`.
- The `PrototypeTraits` depth table is generated data; missing or mismatched specializations would affect binding inheritance metadata and static assertions.

## Unresolved Cross-Chunk References

- `_Deque_iterator` definition and earlier deque helper operators are before line 129708.
- Later code after line 142412 completes `PrototypeTraits<prototypes::id::ScreenOrientation>` and continues the remaining generated trait table.
- Definitions for most `CycleCollectedJSContext` methods are not in this chunk.
- Implementations for `JSGCThingParticipant::TraverseNative`, `JSZoneParticipant::TraverseNative`, `TraceScriptHolder`, and `GetBuildId` are outside this chunk.
- Concrete definitions of Mozilla allocation policies, linked-list primitives, XPCOM smart pointers, hashtables, SpiderMonkey callback types, and `JSJitInfo` are outside this chunk.
