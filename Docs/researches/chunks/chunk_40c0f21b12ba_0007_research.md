# Chunk Research: chunk_40c0f21b12ba_0007

Source: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`  
Line range: 58966-69197

## Scope

This chunk is a preprocessed header section dominated by Mozilla/Servo and SpiderMonkey support declarations pulled into `stylo.hpp`. It begins inside the Servo binding include area, passes through Mozilla utility and container templates, SpiderMonkey GC/hash/rooting APIs, XPCOM cycle-collection interfaces, and ends while defining string classes and readable string utility APIs.

The visible code is almost entirely declarations and inline template/helper implementations. Most nontrivial behavior depends on out-of-line functions declared here but implemented elsewhere.

## APIs and Types

- Servo binding raw/borrowed/strong types:
  - Forward declarations for `ServoCssRules`, `RawServoStyleSheet`, `ServoComputedValues`, `RawServoDeclarationBlock`, `RawServoStyleRule`, `RawServoImportRule`, `RawServoAnimationValue`, `RawServoAnimationValueMap`, `RawServoMediaList`, `RawServoMediaRule`, and `RawServoNamespaceRule`.
  - Gecko aliases such as `RawGeckoNode`, `RawGeckoElement`, `RawGeckoDocument`, `RawGeckoPresContext`, `RawGeckoURLExtraData`, `RawGeckoKeyframeList`, `RawGeckoComputedKeyframeValuesList`, `RawGeckoAnimationValueList`, `RawGeckoStyleAnimationList`, and `RawGeckoFontFaceRuleList`.
  - Borrowed/borrowed-mut/borrowed-or-null pointer aliases and strong wrapper structs with `mPtr` and `Consume()` returning `already_AddRefed`.
  - `mozilla::RefPtrTraits` specializations delegate Servo ARC lifetime management to extern C `Servo_*_AddRef` and `Servo_*_Release` symbols.
  - `DefaultDelete<RawServoStyleSet>` delegates destruction to extern C `Servo_StyleSet_Drop`.

- Event/state and attribute snapshot support:
  - `mozilla::EventStates` wraps a `uint64_t` bitmask with bitwise, comparison, query, and Servo conversion helpers.
  - `mozilla::dom::BorrowedAttrInfo` stores borrowed `nsAttrName` and `nsAttrValue` pointers and supports boolean validity checks.

- Floating point and time primitives:
  - `mozilla::FloatingPoint<T>` traits define bit layout for `float` and `double`.
  - Inline utilities test and construct NaN, infinity, finite values, negative zero, exponent parts, exact int32 conversion, and fuzzy comparisons.
  - `BaseTimeDuration<ValueCalculator>` stores an `int64_t mValue`, converts between ticks and seconds/milliseconds/microseconds, supports arithmetic, comparisons, saturation-ish infinity sentinels, and deleted double operators in favor of named `MultDouble`.
  - `TimeDurationValueCalculator` supplies add/subtract/multiply/divide/modulo operations; `TimeDuration` is the concrete typedef.
  - `TimeStamp` stores `TimeStampValue mValue`, exposes `Now`, `NowLoRes`, process lifecycle hooks, timestamp/duration arithmetic, comparisons, and private weak platform hooks.

- Allocation and vector APIs:
  - `mozilla::MallocAllocPolicy` provides POD allocation wrappers over `malloc`, `calloc`, `realloc`, and `free`.
  - `mozilla::Vector<T, MinInlineCapacity, AllocPolicy>` is an inline-capacity vector with POD and non-POD specializations in `detail::VectorImpl`.
  - Public vector APIs include `initCapacity`, `reserve`, `growBy`, `resize`, `append`, `emplaceBack`, `appendAll`, `appendN`, `insert`, `erase`, `popBack`, raw-buffer extraction/replacement, size accounting, and `swap`.

- SpiderMonkey GC and unique pointer support:
  - `js::UniquePtr` aliases `mozilla::UniquePtr`; `js::MakeUnique` constructs single objects only.
  - GC enums and callbacks include `JSGCMode`, `JSGCInvocationKind`, `JS::gcreason::Reason`, `GCProgress`, `GCDescription`, slice/nursery/cycle-collection callbacks, and incremental/generational GC controls.
  - GC barrier utilities expose objects/scripts/strings to active JS, perform incremental read barriers, and unmark gray cells.
  - RAII classes include `AutoDisableGenerationalGC`, `AutoRequireNoGC`, `AutoAssertNoGC`, `AutoAssertNoAlloc`, `AutoAssertOnBarrier`, `AutoSuppressGCAnalysis`, `AutoAssertGCCallback`, and `AutoCheckCannotGC`.

- Hashing and hash table APIs:
  - `mozilla::HashFunctions` exposes `AddToHash`, `HashGeneric`, `HashString`, `HashBytes`, and `HashCodeScrambler`.
  - `js::HashMap` and `js::HashSet` wrap `detail::HashTable`.
  - Hash policies include `PointerHasher`, generic `DefaultHasher`, pointer specialization, `UniquePtr` specialization, `double`/`float` bitwise hashers, and `CStringHasher`.
  - `HashMapEntry` stores key/value and supports move-only semantics.
  - `detail::HashTableEntry` stores an encoded `keyHash` plus aligned storage and distinguishes free, removed, live, and collision-marked entries.
  - `detail::HashTable` provides open-addressed double hashing with `Ptr`, `AddPtr`, `Range`, and `Enum` cursor types, generation and mutation tracking, rehash/grow/shrink/compact operations, and public lookup/add/remove/rekey APIs.

- Tracing, GC policy, and rooting APIs:
  - `JSTracer` records runtime, weak-map action, tracer kind, and weak-edge behavior.
  - `JS::CallbackTracer` dispatches typed GC edges to virtual handlers and tracks edge naming/index/detail context.
  - Auto context helpers `AutoTracingName`, `AutoTracingIndex`, and `AutoTracingDetails` temporarily mutate callback tracer context.
  - `TraceEdge`, `UnsafeTraceRoot`, `TraceChildren`, `TraceIncomingCCWs`, `JS_GetTraceThingInfo`, and sweep helpers are declared.
  - `JS::GCPolicy` defaults to struct trace/sweep behavior, ignores primitive integer types, handles GC pointers, `JS::Heap<T>`, and `mozilla::UniquePtr<T,D>`.
  - `JS::Heap<T>` wraps GC pointer storage with post barriers and expose-on-read behavior.
  - `JS::TenuredHeap<T>` stores a pointer plus low-bit flags, requiring tenured GC things.
  - `JS::Handle<T>`, `JS::MutableHandle<T>`, `JS::Rooted<T>`, `JS::PersistentRooted<T>`, `js::FakeRooted<T>`, and `js::FakeMutableHandle<T>` provide rooting and handle abstractions.
  - `js::MaybeRooted<T, CanGC/NoGC>` selects real handles/roots or fake non-GC wrappers.
  - `JS::ObjectPtr` wraps `Heap<JSObject*>` with pre-barrier assignment, finalization, weak-pointer update, and tracing hooks.
  - Comparison operator templates make heap/rooted/handle wrappers comparable to each other, raw element types, pointer base types, and `nullptr`.

- XPCOM cycle collection:
  - `TraceCallbacks` declares overloads for tracing common JS heap pointer wrappers and raw `JSObject**`.
  - `TraceCallbackFunc` adapts a function pointer callback into the `TraceCallbacks` interface.
  - `nsCycleCollectionParticipant` defines `TraverseNative`, `TraverseNativeAndJS`, `Root`, `Unlink`, `Unroot`, `ClassName`, `Trace`, skip checks, and `DeleteCycleCollectable`.
  - `nsScriptObjectTracer` requires JS tracing; `nsXPCOMCycleCollectionParticipant` adds XPCOM root/unroot/trace behavior and COM type info.
  - `DowncastCCParticipant` dispatches XPCOM vs non-XPCOM downcasts.

- String APIs:
  - Forward declarations and typedefs establish `nsAString`, `nsACString`, `nsString`, `nsCString`, dependent strings, substring tuple types, flat string aliases, and iterator types.
  - `nsReadingIterator<CharT>` and `nsWritingIterator<CharT>` hold start/end/current pointers and support pointer-like iteration and bounded `advance`.
  - `mozilla::detail::nsStringRepr` and `nsCStringRepr` hold `mData`, `mLength`, and `mFlags`, with flags for terminated, voided, shared, owned, fixed, literal, and class-fixed storage.
  - `nsAString` and `nsACString` expose read/write access, assignment, adoption, replacement, append, insert, cut, split, capacity/length management, span conversion, mutability preparation, memory sizing, void-state handling, strip helpers, and comparison operators.
  - `nsACString` additionally exposes byte-span conversions for `Span<uint8_t>` and `Span<const uint8_t>`.
  - `nsSubstringSplitter` and `nsCSubstringSplitter` expose iterable split views backed by arrays of dependent substrings.
  - `nsSubstringTuple` and `nsCSubstringTuple` represent lazy concatenation fragments and define `operator+`.
  - `nsDependentSubstring` and `nsDependentCSubstring` provide non-owning substring rebinding and helpers `Substring`, `StringHead`, and `StringTail`.
  - `nsReadableUtils` declares string conversion, append, search, case conversion, ASCII/UTF-8 checks, allocation helpers, and comparison helpers.
  - The chunk ends while declaring `nsString`, including constructors, assignment, `get`, indexed character access, `Find`, `RFind`, character-set searches, and `EqualsIgnoreCase`.

## Control Flow

- Servo lifetime management is indirect: C++ `RefPtrTraits` call extern C Servo retain/release hooks; actual reference count behavior is external.
- `EventStates` control flow is simple bitmask composition and testing.
- `BaseTimeDuration` control flow handles special tick sentinels before calling platform conversion hooks; arithmetic is delegated to `ValueCalculator`. `TimeStamp` arithmetic detects unsigned wraparound and clamps to null for certain underflow/overflow cases.
- `Vector` growth chooses between inline storage conversion, heap growth, and POD `realloc` paths:
  - Single-element growth doubles capacity, with overflow checks and occasional extra capacity if power-of-two rounding leaves room.
  - Multi-element growth computes a minimum capacity then rounds size up to a power of two.
  - POD elements use assignment/realloc and skip destruction; non-POD elements use placement new, move construction, and destructor calls.
- GC barrier helpers early-return for nursery objects and cross-runtime ownership, then conditionally perform incremental barriers or gray unmarking.
- `HashTable` lookup uses:
  - `prepareHash` to scramble and reserve free/removed/collision hash values.
  - primary index `hash1`, then double hashing via `hash2` and `applyDoubleHash`.
  - removed-entry tracking during add lookup so insertion can reuse tombstones.
  - collision-bit marking on probed entries.
- `HashTable` mutation flow:
  - `init` computes a power-of-two capacity from requested length and load factor.
  - `add` checks stale/invalid `AddPtr`, optionally reuses removed entries, checks overload, rehashes if needed, then constructs in-place.
  - `remove` either tombstones or clears entries depending on collision state, decrements live count, and may shrink.
  - `rekeyWithoutRehash` moves an entry out, mutates its key, removes the old slot, and reinserts using the new lookup.
  - `Enum` defers compaction/checks until destruction after removals or rekeys.
- Rooting control flow registers stack roots on construction and unlinks them in destructors. Persistent roots register into root lists and can be reset/removed later.
- `nsCycleCollectionParticipant::TraverseNativeAndJS` first calls native traversal and, when configured, invokes JS tracing through `TraceCallbackFunc`.
- String mutating APIs funnel high-level operations through `Replace`, `ReplaceASCII`, `ReplaceLiteral`, `SetLength`, `EnsureMutable`, `MutatePrep`, and `ReplacePrep` declarations. The inline control flow mostly computes positions/lengths and delegates.

## State and Invariants

- Servo strong wrappers own raw Servo pointers until `Consume()` transfers into `already_AddRefed`; borrowed aliases do not encode lifetime beyond pointer type.
- `EventStates::mStates` is the sole event-state bitmask and is exposed as both internal and Servo values.
- Time duration values reserve `INT64_MAX` and `INT64_MIN` as positive/negative infinity sentinels. `TimeStamp` nullness is `mValue == 0`.
- `Vector` core state is `mBegin`, `mLength`, and `mTail.mCapacity`; inline storage is active when `mBegin == inlineStorage()`.
- `HashTableEntry::keyHash` uses `0` for free, `1` for removed, and bit `1` as a collision marker, so live key hashes must be greater than `1` and have collision bit masked as needed.
- `HashTable` tracks `gen`, `mutationCount`, `entryCount`, `removedCount`, `hashShift`, and table pointer. Cursor classes cache generation/mutation data to detect stale pointers/ranges in debug/assert builds.
- `JS::Heap<T>` must remain binary-compatible with `T`; reads expose to active JS and writes call post barriers.
- `TenuredHeap<T>` stores pointer bits plus three flag bits, so pointer alignment and tenuring are required.
- Rooted and persistent rooted classes rely on external `RootingContext` root lists and `MapTypeToRootKind<T>`.
- String representations are fixed to exactly data pointer, length, and flags; `static_assert` rejects added fields in `nsAString` and `nsACString`.
- String flags determine ownership, sharing, mutability, void state, literal storage, and termination. `ForgetSharedBuffer` resets shared strings to the static empty buffer.

## Dependencies

- Mozilla base templates and utilities: `RefPtrTraits`, `already_AddRefed`, `DefaultDelete`, `UniquePtr`, `LinkedListElement`, `Span`, `MakeSpan`, `MallocSizeOf`, `fallible_t`, `AlignedStorage2`, type traits, `Forward`, `Move`, `Swap`, `PodAssign`, `BitwiseCast`, `RoundUpPow2`, `RotateLeft`, `MaxValue`, `AssertedCast`, and `NS_ABORT_OOM`.
- Platform/runtime hooks: `malloc`, `calloc`, `realloc`, `free`, `memset`, `strlen`, `strcmp`, stream insertion, `std::max`, `std::min`, variadic formatting, and C integer conversion declarations.
- Servo extern C hooks: `Servo_*_AddRef`, `Servo_*_Release`, and `Servo_StyleSet_Drop`.
- Time platform hooks: `BaseTimeDurationPlatformUtils::*`, `TimeStamp::Now`, `Startup`, `Shutdown`, `ProcessCreation`, `RecordProcessRestart`, and `ComputeProcessUptime`.
- SpiderMonkey GC/runtime types and hooks: `JSContext`, `JSRuntime`, `JSObject`, `JSString`, `JSScript`, `Zone`, `JSCompartment`, `GCCellPtr`, `TraceKind`, `RootingContext`, `RootedListHeads`, `MapTypeToRootKind`, nursery checks, gray marking checks, incremental barrier checks, tracing functions, and OOM helpers.
- XPCOM/cycle collection types: `nsISupports`, `nsIID`, `nsresult`, `nsCycleCollectionTraversalCallback`, `nsTArray`, and JS tracing callback infrastructure.
- String implementation dependencies not defined in this chunk: `nsCharTraits`, `nsStringBuffer`/shared-buffer machinery implied by flags, comparator implementations, substring/dependent string method definitions, and conversion/search utility implementations.

## Risks and Edge Cases

- This is preprocessed source; many `do { } while (0)` blocks represent stripped assertions/macros. Generated bindgen tests may see unusual inline bodies and macro-expanded crash paths rather than original source intent.
- Servo borrowed pointer aliases are raw pointers; type names encode borrowing but C++ cannot enforce lifetime, mutability, or nullability.
- `RefPtrTraits` and `DefaultDelete` depend on matching extern C symbols. Missing or mismatched Servo symbols would break linking or lifetime behavior.
- `TimeDurationValueCalculator` arithmetic uses plain integer operations for most paths; overflow behavior is not generally saturated except for selected timestamp/double conversion cases.
- `Vector` inline-to-heap transition and raw-buffer extraction/replacement are sensitive to POD classification, object move/destruction semantics, and allocation failures.
- `Vector::swap` contains a `static_assert(N == 0)`, so inline-storage vectors cannot use that swap implementation.
- `HashTable` depends on power-of-two capacities, reserved hash values, correct collision-bit propagation, and stable hash policies. Any stale `Ptr`/`AddPtr` use after mutation is risky despite debug generation checks.
- `HashTable::Ptr::isValid()` returns true when `entry_` is null, so the naming is counterintuitive: callers use it to detect an invalid/default pointer.
- `HashTable` uses bitfields for `gen` and `hashShift`; generation can wrap in principle, and hash sizing assumes `HashNumber` bit width.
- GC barrier wrappers rely on correct `BarrierMethods` specialization. Incorrect pointer type classification can skip required object post barriers or assert that object subclasses are not passed as generic pointers.
- `TenuredHeap` assumes low pointer bits are available for flags and asserts tenuring on non-null pointers.
- `MaybeRooted<T, NoGC>` conversion to real handles intentionally crashes; callers must not use handle conversion in no-GC paths.
- String methods expose both infallible and fallible variants. Infallible mutation paths call `AllocFailed`/`NS_ABORT_OOM` on allocation failure.
- `nsAString` and `nsACString` have many overloads accepting sentinel length `size_type(-1)`; out-of-line implementations must handle null termination and capacity checks consistently.
- `Span<uint8_t>` conversions on `nsACString` reinterpret the same byte buffer. This is convenient but depends on char storage being byte-addressable and mutable when writing.
- Dependent substring classes are non-owning; returned `Substring`, `StringHead`, and `StringTail` views can dangle if the source string/storage lifetime ends or mutates.

## Unresolved Cross-Chunk References

- Actual definitions for Servo ARC functions and `Consume()` methods are outside this chunk.
- `ServoElementSnapshot`, `NodeInfo`, `nsAttrName`, and `nsAttrValue` are only partially visible or continue in other chunks.
- `mozilla::Vector` relies on helper templates and macros defined before this range, including type traits, allocation overflow masks, placement-new tags, and pointer range helpers.
- `HashTable` references `ScrambleHashCode`, `HashNumber`, OOM policy internals, and several debug/assert mechanisms that are defined outside this chunk.
- SpiderMonkey GC functions, object model types, `RootingContext`, root-kind mapping, barrier internals, and tracing/sweeping implementations are external.
- `JS::Heap<T>` references `unsafeSet` in the `MovableCellHasher<JS::Heap<T>>` specialization, but no `unsafeSet` member is visible in the shown `Heap<T>` definition; this may be supplied elsewhere by preprocessing differences, a later declaration, or an API mismatch relevant to bindgen exposure.
- `TraceCallbacks` virtual overload implementations and `TraceCallbackFunc` method bodies are declared but not defined here.
- XPCOM cycle collection participant implementations, `NoteJSChild`, and skip/delete behavior are outside this chunk.
- String storage, mutation, comparator, tuple, dependent substring, and readable utility implementations are declared but mostly out-of-line.
- The chunk ends mid-`nsString` declaration, so the rest of `nsString`, `nsCString`, concrete string classes, and related helpers must be covered by following chunks.
