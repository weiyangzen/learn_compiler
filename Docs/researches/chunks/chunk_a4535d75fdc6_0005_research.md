# Chunk Research: chunk_a4535d75fdc6_0005

Source path: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`
Line range: 39899-49647

## Scope

This chunk is a preprocessed header slice. It starts mid-include with the end of the prior chunk's namespace/template context, then covers large portions of GCC 6.3.1 standard-library headers and Mozilla/SpiderMonkey support headers pulled into `stylo.hpp`. It ends mid-`<atomic>` at the declaration of `std::atomic_flag_test_and_set`.

Major source regions visible in this chunk:

- GCC `<random>` internals: `std::uniform_int_distribution`.
- GCC `<algorithm>` internals and public algorithm templates.
- GCC `<array>`: `std::array`, tuple integration, and `get`.
- Mozilla `Span.h`: `mozilla::Span`, iterators, byte views, and `MakeSpan` helpers.
- Mozilla `EnumeratedArray.h`, `LinkedList.h`, `ArrayUtils.h`, `PodOperations.h`, `DebugOnly.h`, `EndianUtils.h`, `OperatorNewExtensions.h`, `Variant.h`, and `Result.h`.
- SpiderMonkey public type declarations from `js/Result.h`, `js/TypeDecls.h`, `js/TraceKind.h`, and `jspubtd.h`.
- Start of GCC `<atomic>` and `bits/atomic_base.h`.

## APIs and Types

### Standard-library APIs

- `std::uniform_int_distribution<_IntType>` with nested `param_type`, `result_type`, constructors, `reset`, `a`, `b`, `param`, `min`, `max`, `operator()`, `__generate`, equality, and a private `_M_param`.
- `<algorithm>` helper and public templates, including search/find helpers, partitioning, remove/copy/unique/reverse/rotate/random-shuffle/shuffle/sort/stable-sort/partial-sort/nth-element/binary-search/merge/set-operation/heap/min-max/permutation/is-permutation algorithms. Many functions are preprocessed libstdc++ internals prefixed with `__`.
- `std::array<_Tp, _Nm>` and `std::__array_traits`, with fixed-size storage, element access, iterators, `fill`, `swap`, relational operators, `get`, and tuple protocol specializations (`tuple_size`, `tuple_element`, tuple-like marker).
- `<atomic>` base APIs: `std::memory_order`, `std::atomic_flag`, `std::__atomic_base<_ITp>`, `std::__atomic_base<_PTp*>`, `std::atomic<bool>`, generic `std::atomic<_Tp>`, pointer specialization `std::atomic<_Tp*>`, integral specializations, fixed-width typedefs, and the first atomic flag free functions.

### Mozilla utility APIs

- `mozilla::narrow_cast<T>(U&&)` performs a forwarding `static_cast`.
- `mozilla::dynamic_extent` is `MaxValue<size_t>::value`, used by `Span`.
- `mozilla::Span<ElementType, Extent>` models a non-owning contiguous view with:
  - Type aliases for element, pointer, reference, iterator, const iterator, reverse iterator, and extent.
  - Constructors from null, pointer/length, pointer pair, C arrays, `std::array`, `mozilla::Array`, `mozilla::UniquePtr`, generic containers with `data()`/`size()`, and compatible `Span`s.
  - Slicing APIs: compile-time and runtime `First`, `Last`, `Subspan`, plus `From`, `To`, and `FromTo`.
  - Size/data APIs: `Length`, `size`, `LengthBytes`, `size_bytes`, `IsEmpty`, `empty`, `Elements`, `data`.
  - Bounds-checked indexing via release assertions in `operator[]`, `at`, and `operator()`.
  - Iterator creation through `begin/end/cbegin/cend/rbegin/rend`.
- `mozilla::span_details::span_iterator` is a random-access iterator that stores a `Span*` plus index and asserts bounds and same-span ordering/difference operations.
- `mozilla::AsBytes` and `mozilla::AsWritableBytes` reinterpret a `Span<T>` as byte spans with compile-time byte extents when possible.
- `mozilla::MakeSpan` overloads build spans from pointer/length, pointer pair, C arrays, `mozilla::Array`, generic containers, smart-pointer-like objects, and zero-terminated char/char16 strings.
- `mozilla::EnumeratedArray<IndexType, SizeAsEnumValue, ValueType>` wraps `mozilla::Array<ValueType, kSize>` and indexes by enum-like values.
- `mozilla::LinkedListElement<T>`, `mozilla::LinkedList<T>`, and `mozilla::AutoCleanLinkedList<T>` provide intrusive circular doubly linked list storage with a sentinel node. `RefPtr<T>` elements get AddRef/Release hooks through `LinkedListElementTraits`.
- `mozilla::PointerRangeSize`, `ArrayLength`, `ArrayEnd`, and `IsInRange` provide array and pointer-range helpers.
- POD helpers include `PodZero`, `PodArrayZero`, `PodAssign`, `PodCopy`, `PodMove`, `PodEqual`, and array overloads.
- `mozilla::DebugOnly<T>` compiles to no-op storage/operations in this preprocessed configuration.
- Endian helpers define `detail::Swapper`, `detail::EndianUtils`, `detail::Endian`, `detail::EndianReadWrite`, and public `LittleEndian`, `BigEndian`, `NetworkEndian`, and `NativeEndian`.
- `mozilla::NotNullTag` and placement `operator new(size_t, mozilla::NotNullTag, void*)` support non-null placement construction.
- `mozilla::Variant<Ts...>` stores one of several distinct types in aligned raw storage with a generated tag type. It exposes construction, copy/move, assignment, destruction, `is<T>`, equality, `as<T>`, `extract<T>`, `match`, and `AsVariant`.
- `mozilla::Result<V, E>` and `mozilla::GenericErrorResult<E>` provide an ok/error result abstraction with storage selected by `SelectResultImpl`: variant storage, null-is-ok reference storage, low-bit pointer tagging, or packed variant.

### SpiderMonkey APIs

- JS forward declarations: `JSContext`, `JSFunction`, `JSObject`, `JSScript`, `JSString`, `JSAddonId`, `jsid`, `JS::Value`, handle/root templates, and many public structs/classes from `jspubtd.h`.
- Handle/root aliases: `HandleFunction`, `HandleId`, `HandleObject`, `HandleScript`, `HandleString`, `HandleSymbol`, `HandleValue`, corresponding `MutableHandle`, `Rooted`, and `PersistentRooted` aliases.
- `JS::Result<V = Ok, E = Error&>` aliases `mozilla::Result`, with `JS::Error` and `JS::OOM`.
- `JS::TraceKind`, `JS::RootKind`, mapping templates (`MapTypeToTraceKind`, `MapTraceKindToRootKind`, `MapTypeToRootKind`), and two `DispatchTraceKindTyped` overloads.
- Public enums and callbacks: `JSVersion`, `JSType`, `JSProtoKey`, `JSInitCallback`, `JSTraceDataOp`, `OffThreadCompileCallback`, `HeapState`, `StackKind`.
- Heap state helpers: `CurrentThreadHeapState` declaration and inline predicates for busy/tracing/collecting states.
- Rooting structures: `JS::AutoGCRooter`, `JS::RootingContext`, `RootedListHeads`, and stack-limit/root-list state.

## Control Flow

- `uniform_int_distribution::operator()` chooses among three paths based on the random generator range relative to requested range:
  - Generator range larger than target: rejection sampling with a scaling factor.
  - Generator range smaller than target: recursive composition of multiple generator draws.
  - Equal ranges: direct subtraction of generator minimum.
- Algorithm templates dispatch on iterator category and comparator/predicate wrappers. Notable patterns include:
  - Linear search for input iterators and unrolled search for random-access iterators.
  - Binary partition point using `distance`, halving, and `advance`.
  - Sort paths built from introsort, insertion sort, heap selection, merge buffers, and stable merge logic.
  - Public algorithms generally validate concepts in erased assertion placeholders, then forward to internal `std::__...` implementations.
- `Span` construction funnels into `storage_type`, which stores a pointer plus an extent object. Runtime slicing validates boundaries with release assertions, then returns new spans pointing into the original storage.
- `span_iterator` operations validate non-null span, in-range index transitions, and same-span comparisons. Increment/decrement/arithmetic mutate the stored index.
- `LinkedListElement` insert/remove manipulates neighboring `mNext`/`mPrev` pointers and invokes `Traits::enterList/exitList`. Moving a list element rewires the neighboring nodes to point at the new object and resets the moved-from element to a self-loop.
- `LinkedList` operations delegate to the sentinel's unsafe insertion helpers. `popFirst`/`popLast` detach the element if present; `clear` repeatedly pops until empty.
- POD operations are mostly direct `memset`, `memcpy`, `memmove`, or loops. `PodCopy` uses per-element assignment below 128 elements and `memcpy` otherwise; volatile copy always loops.
- Endian operations use compile-time source/destination endian template parameters. Matching endian paths return or copy unchanged; mismatching paths use `Swapper<T>::swap` or per-element byte-copy unions.
- `VariantImplementation` recursively dispatches by active tag/type for construction, destruction, equality, and matcher invocation. `Variant` assignment destroys the current value and placement-news a replacement object.
- `Result` delegates storage and unwrap operations to the selected implementation. `map` and `andThen` branch on `isOk()`, forwarding ok values to callbacks and error values through result construction.
- `DispatchTraceKindTyped` uses `switch (traceKind)` to invoke either a templated functor call by static type or a functor call with a typed pointer. Invalid trace kinds crash through the preprocessed `MOZ_CRASH` path.
- Atomic operations directly wrap GCC `__atomic_*` builtins with default `memory_order_seq_cst`, including arithmetic, bitwise fetch operations, compare-exchange, flag test/set, and clear.

## State and Invariants

- `uniform_int_distribution` stores only `_M_param`, whose `param_type` owns `_M_a` and `_M_b`.
- `std::array` owns an inline aggregate array through `__array_traits`.
- `Span` owns no elements. It stores only `data_` and an extent. Its invariants require null only with zero length, non-null for nonzero length, and fixed extents to match runtime lengths.
- `span_iterator` state is `(span_, index_)`; arithmetic and ordering are valid only inside the same span.
- `EnumeratedArray` owns `mArray`; enum values are cast to `size_t` without runtime bounds checks.
- `LinkedListElement` state is `(mNext, mPrev, mIsSentinel)`. A self-loop means "not in list" for non-sentinel elements and "empty list" for sentinel. The destructor removes non-sentinel elements still linked.
- `LinkedList` owns one sentinel element. `AutoCleanLinkedList` owns deletion responsibility for popped elements during destruction.
- `Variant` stores `rawData` plus a tag; only the active type's lifetime is valid.
- `Result` storage depends on template traits; pointer/reference specializations may use null or low-bit tagging instead of a full `Variant`.
- `RootingContext` includes per-root-kind root list heads, an auto-rooter stack, compartment/zone pointers, and native stack limits.
- `std::__atomic_base` owns an aligned scalar or pointer field and has deleted copy/assignment. The generic `std::atomic<_Tp>` requires trivially copyable, nonzero-sized `_Tp`.

## Dependencies

- The standard library portions depend on libstdc++ internals: iterator traits/categories, type traits, numeric limits, `std::common_type`, `std::make_unsigned`, comparator/predicate wrappers in `__gnu_cxx::__ops`, heap/sort internals, `std::reverse_iterator`, and GCC `__atomic_*` builtins.
- Mozilla templates depend heavily on prior chunks for `mozilla::Forward`, `Move`, `Array`, `UniquePtr`, `RefPtr`, `EnableIf`, `Conditional`, `RemoveCV`, `RemoveConst`, `RemoveReference`, `AddPointer`, `IsConvertible`, `IsConst`, `IsSame`, `IsBaseOf`, `IsVoid`, `IsEmpty`, `IsDefaultConstructible`, `AlignmentFinder`, `tl::Max`, `ReleaseAssertedCast`, `MallocSizeOf`, and assertion/crash helpers such as `AnnotateMozCrashReason`.
- C library dependencies include `memset`, `memcpy`, `memmove`, `memcmp`, `strlen`, integer typedefs, `uintptr_t`, `ptrdiff_t`, and `size_t`.
- SpiderMonkey declarations depend on root/handle template definitions outside this chunk for actual behavior. Many classes are forward declarations only.
- Atomics depend on GCC/libstdc++ memory-order definitions and compiler builtins; this chunk begins inside `mozilla/Atomics.h` includes but does not yet show Mozilla's atomic wrapper definitions.

## Risks and Bindgen-Relevant Notes

- This chunk is dominated by template-heavy standard-library code. Bindgen tests may need to ignore or normalize many libstdc++ implementation details that are environment-specific to GCC 6.3.1 paths and preprocessor output.
- Numerous `do { } while (0);` placeholders are stripped assertions/debug checks from the preprocessed source. They signal original validation points but do not expose useful C ABI behavior.
- `Span`, `Variant`, `Result`, and standard algorithms are mostly C++ templates. Their declarations may affect name lookup and type layout when instantiated, but most are not directly bindgen-friendly as FFI APIs.
- `Span` exposes raw pointer and size layout indirectly through private `storage_type`; exact layout can vary by fixed versus dynamic extent because `storage_type` inherits from `extent_type<Extent>`.
- `LinkedListElement` performs intrusive pointer rewiring and has destructor side effects. Moving linked elements changes neighboring nodes and can alter reference counts for `RefPtr<T>` specializations.
- `Variant` and `Result` use placement new, manual destruction, aligned raw storage, and possible pointer tagging. These are high-risk for automatic layout assumptions unless instantiated types and selected packing strategy are known.
- Endian utilities rely on type sizes of exactly 2, 4, or 8 for `Swapper<T>` specializations. Other sizes have only a forward declaration in this chunk.
- `DispatchTraceKindTyped` has hard crash behavior for invalid enum values; enum value stability matters for callers dispatching on GC trace kinds.
- Atomic code includes volatile and non-volatile overloads, deleted copy operations, strict memory-order expectations, and compiler builtins. The chunk ends before the free-function atomic API set is complete.

## Unresolved Cross-Chunk References

- The first lines close prior template/namespace context before entering `uniform_int_distribution`; the owning include/state from the previous chunk is not visible here.
- Several Mozilla foundational templates and macros used by `Span`, `Variant`, `Result`, and linked lists are defined earlier: type traits, move/forward helpers, assertion/crash machinery, `Array`, smart pointers, and `MallocSizeOf`.
- `nsTArray.h`, `nsCycleCollectionNoteChild.h`, and `nsCycleCollectionTraversalCallback.h` are only entered by line markers here; their substantive declarations likely continue outside this chunk.
- `JS::Handle`, `MutableHandle`, `Rooted`, and `PersistentRooted` are forward-declared or aliased, but their definitions are not in this chunk.
- `JS::AutoGCRooter` constructors, `trace`, `traceAll`, `traceAllWrappers`, `RootingContext` constructor, `traceStackRoots`, and `checkNoGCRooters` are declared but not defined here.
- `JS::CurrentThreadHeapState`, `js::CurrentThreadCanAccessRuntime`, `GetContextCompartment`, and `GetContextZone` are declarations only.
- `mozilla/Atomics.h` has line markers before the libstdc++ `<atomic>` include, but Mozilla-specific atomic wrapper types are not visible before this chunk ends.
- The chunk ends in the middle of the `<atomic>` free-function declarations at `std::atomic_flag_test_and_set`; the remainder of `<atomic>` continues in the next chunk.
