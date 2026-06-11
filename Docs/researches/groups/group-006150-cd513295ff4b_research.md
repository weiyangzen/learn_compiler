## `sources/llvm-project/llvm/include/llvm/ADT/APFloat.h`
Purpose: declares LLVM’s arbitrary-precision floating-point model, used for target-independent constant folding, parsing, printing, and exact IEEE-like behavior across many formats.

Important symbols/configuration:
- `APFloatBase` centralizes enums and helpers: `Semantics`, `roundingMode`, `opStatus`, `fltCategory`, and `fltSemantics` queries.
- `fltSemantics` describes per-format ABI/layout details: exponent bounds, precision, storage width, NaN/Inf behavior, signedness, zero encoding, sign-bit position.
- Built-in semantics cover standard IEEE types plus PPC double-double, x87 extended, TF32, multiple FP8/FP6/FP4 microscaling variants.
- `detail::IEEEFloat` is the main implementation for most semantics; `detail::DoubleAPFloat` is the special two-component implementation for `PPCDoubleDouble`.
- `APFloat` is the public wrapper that dispatches through `APFLOAT_DISPATCH_ON_SEMANTICS` and a tagged union `Storage`.

Dependencies:
- Heavy dependence on `APInt` and `ArrayRef` for significand/int conversion and bignum arithmetic.
- Uses LLVM support types like `RoundingMode`, `Expected`, `raw_ostream`, `float128`.

Integration role:
- This is the floating-point constant engine used by frontends, optimizers, IR constant evaluation, intrinsic lowering, and textual parsing/printing.
- Header-level inlines expose IEEE min/max variants (`minnum`, `maximum`, etc.), `ilogb`, `scalbn`, `frexp`, and bitcast/conversion helpers.

Risks:
- Semantics dispatch relies on pointer identity of global `fltSemantics` singletons; misuse with ad hoc semantics objects would be dangerous.
- PPC double-double remains partially transitional: `S_PPCDoubleDoubleLegacy` exists as a fallback and comments explicitly call it inaccurate.
- `APFloat` equality and hashing intentionally distinguish bitwise cases like `+0` vs `-0`; callers must choose `compare` vs `bitwiseIsEqual` carefully.
- Many APIs assert equal semantics between operands; cross-format arithmetic requires explicit `convert()` first.

Study notes:
- Read `fltSemantics`, then `IEEEFloat` public API, then `APFloat` forwarding layer.
- The header documents subtle non-IEEE formats well; this matters for ML/accelerator FP8 behavior and NaN encoding differences.
- Inline helpers near the end show the intended public semantic model better than the private implementation details.

## `sources/llvm-project/llvm/include/llvm/ADT/APInt.h`
Purpose: declares LLVM’s arbitrary-precision integer type, the foundational constant integer/bignum facility for IR semantics and for other ADTs like `APFloat`.

Important symbols/configuration:
- `APInt` stores either one inline `uint64_t` or heap-backed words (`pVal`), with fixed `BitWidth`.
- Public API spans construction, arithmetic, bitwise ops, shifts/rotates, comparisons, resizing (`trunc`, `sext`, `zext`), conversion, string I/O, and math helpers.
- `APIntOps` adds higher-level algorithms: averages, extended multiply, power, GCD, funnel shifts, carry-less multiply, rounding division, quadratic wrap solver.
- Static `tc*` routines are the low-level word-array primitives shared by `APInt` and `APFloat`.

Dependencies:
- Uses LLVM support utilities like `MathExtras`, `float128`, `DenseMapInfo`, `FoldingSetNodeID`, `raw_ostream`.
- Exposes raw-word access and word-based helpers for other subsystems.

Integration role:
- This is the integer semantics core for constant evaluation, IR attributes, target-independent codegen utilities, hashing, and serialization helpers.
- `APFloat` depends directly on `APInt::WordType` and the `tc*` bignum routines.

Risks:
- Most binary operations assert identical bit widths; callers must normalize widths explicitly.
- Zero-bit integers are supported, but many “signed” concepts are undefined there; code must respect documented edge cases.
- Inline fast paths and slow-case split mean behavior is centralized, but performance-sensitive callers should still understand single-word vs multiword costs.
- `bitsToFloat`/`bitsToDouble` are raw reinterpretations, not numeric conversions.

Study notes:
- Start with storage invariants and width rules; they explain most API behavior.
- The `tc*` section is especially important for understanding how LLVM reuses APInt as a generic bignum backend.
- Compare signed/unsigned pairs (`sdiv`/`udiv`, `slt`/`ult`) carefully; value storage is always unsigned, interpretation is contextual.

## `sources/llvm-project/llvm/include/llvm/ADT/APSInt.h`
Purpose: thin signedness-aware wrapper around `APInt`, giving arbitrary-width integers that remember whether they should be interpreted as signed or unsigned.

Important symbols/configuration:
- `APSInt : public APInt` adds one bit of state: `IsUnsigned`.
- Arithmetic/comparison operators preserve and require matching signedness.
- `extend`, `extOrTrunc`, `operator>>`, `%`, `/`, and relational operators select signed or unsigned `APInt` behavior based on `IsUnsigned`.
- `compareValues` handles width/signedness mismatches by extending operands and special-casing negative signed values.

Dependencies:
- Directly depends on `APInt`; uses LLVM `StringRef`, `FoldingSetNodeID`, `raw_ostream`, and `DenseMapInfo`.

Integration role:
- Common frontend/semantic-analysis type for integer literals and constant expressions where sign interpretation matters.
- Bridges `APInt`’s raw-width semantics to language-level “signed vs unsigned” reasoning.

Risks:
- Many operators assert matching signedness; mixed-signed APSInt usage must go through `compareValues` or explicit normalization.
- `APSInt::get(int64_t)` returns a signed 64-bit value, while `getUnsigned` is separate; choosing the wrong constructor can silently alter semantics.
- Inheritance from `APInt` means base-class APIs remain accessible even when they bypass signedness intent.

Study notes:
- The class is intentionally small; most real behavior lives in `APInt`.
- `compareValues` is the key routine to read for understanding cross-width/cross-signedness comparisons.
- Treat this as a semantic wrapper, not a separate arithmetic implementation.

## `sources/llvm-project/llvm/include/llvm/ADT/AddressRanges.h`
Purpose: normalized address-range containers for interval containment and lookup, including a map-like variant with per-range values.

Important symbols/configuration:
- `AddressRange` models half-open intervals `[Start, End)`.
- `AddressRangesBase<T>` stores sorted, normalized `SmallVector<T>` and provides containment/search via `partition_point`.
- `AddressRanges` merges intersecting and adjacent ranges on insertion.
- `AddressRangesMap` stores `AddressRangeValuePair` and splits/avoids overlaps instead of merging; adjacent ranges remain distinct.

Dependencies:
- Uses `SmallVector`, `STLExtras`, `partition_point`, and `std::optional`.

Integration role:
- Suitable for debug info, code layout, relocation coverage, sampled address ownership, or any subsystem needing compact normalized address interval sets.

Risks:
- `AddressRangesBase::find` assumes invariants: sorted, non-overlapping, valid ranges. Incorrect direct mutation of `Ranges` would break lookup correctness.
- `AddressRangesMap::insert` ignores fully overlapped new segments rather than replacing existing values; behavior is append-only/non-destructive, not a full interval-assignment map.
- `AddressRange::empty()` returns `uint64_t`, not `bool`; harmless but atypical.

Study notes:
- The distinction between merge semantics (`AddressRanges`) and split/no-overwrite semantics (`AddressRangesMap`) is the main thing to remember.
- Lookup is containment-based, not generic overlap search.

## `sources/llvm-project/llvm/include/llvm/ADT/AllocatorList.h`
Purpose: `std::list`-like container backed by an LLVM allocator, usually for arena allocation patterns with local ownership.

Important symbols/configuration:
- Template `AllocatorList<T, AllocatorT>` privately inherits the allocator and stores nodes in `simple_ilist<Node>`.
- `Node` wraps `T` and `ilist_node`.
- `Cloner` and `Disposer` integrate `simple_ilist` cloning/erasure with allocator-managed construction/destruction.
- Alias `BumpPtrList<T>` specializes for `BumpPtrAllocator`.

Dependencies:
- Built on `ilist_node`, `simple_ilist`, iterator adapters, and `llvm/Support/Allocator.h`.

Integration role:
- Lets LLVM subsystems keep stable intrusive-list structure while owning element storage through bump allocators or similar region allocators.
- Good fit where node allocation strategy matters more than standard allocator interoperability.

Risks:
- Copy assignment clones nodes but does not explicitly reset allocator state first; correctness depends on `cloneFrom` disposal behavior.
- `resetAlloc()` requires `empty()` and asserts otherwise; misuse with bump allocators could invalidate outstanding storage assumptions.
- No `splice()` by design because allocator ownership makes cross-list node transfer unsafe.

Study notes:
- This is not a general-purpose STL allocator container; it is an ownership wrapper around intrusive list mechanics.
- The private allocator inheritance is an optimization pattern to exploit empty-base optimization and direct placement `new (getAlloc())`.

## `sources/llvm-project/llvm/include/llvm/ADT/Any.h`
Purpose: LLVM’s `std::any`-like type-erased container for copyable values, with cross-DSO type identity handling.

Important symbols/configuration:
- `Any` stores `std::unique_ptr<StorageBase>`.
- `StorageImpl<T>` owns a `T`, supports cloning, and reports a type ID via address of `TypeId<T>::Id`.
- `TypeId<T>::Id` is explicitly non-const and initialized to `1` to avoid linker/section issues across compilers and DSOs.
- `any_cast` overloads assert on bad casts for reference/value forms and return null for pointer forms.

Dependencies:
- Uses LLVM `remove_cvref_t` helper and `Compiler.h`; otherwise standard `<memory>` and type traits.

Integration role:
- Provides lightweight type erasure in LLVM codebases that cannot rely uniformly on `std::any` behavior or want LLVM-specific ABI/linkage handling.

Risks:
- Only copy-constructible payloads are accepted by the forwarding constructor.
- Wrong non-pointer `any_cast` is assertion-based, not exception-based.
- Type identity depends on the exact decayed type; cv/ref mismatches are normalized, but distinct aliases/types still differ.

Study notes:
- The DSO/linker comments are core to understanding why this exists instead of a trivial `std::any` wrapper.
- The SFINAE on the forwarding constructor is there to avoid recursive copy-constructibility problems with types convertible from `Any`.

## `sources/llvm-project/llvm/include/llvm/ADT/ArrayRef.h`
Purpose: non-owning contiguous slice types for immutable and mutable arrays, heavily used across LLVM APIs to avoid template/container coupling.

Important symbols/configuration:
- `ArrayRef<T>` stores `const T *Data` and `size_t Length`.
- `MutableArrayRef<T>` derives from `ArrayRef<T>` and re-exposes mutable access.
- Constructors accept single elements, pointer+length, ranges, arrays, `SmallVector`, `std::vector`, `std::array`, and initializer lists.
- Provides slice/drop/take helpers, equality/ordering, conversion to `std::vector`, hashing, and `DenseMapInfo`.

Dependencies:
- Depends on `Hashing`, `STLExtras`, `SmallVector`, `xxhash`, plus standard container headers.

Integration role:
- One of LLVM’s core API surface types; used to pass contiguous data cheaply without ownership transfer.
- `APInt` and `APFloat` use it for word arrays and conversion buffers.

Risks:
- Lifetime is entirely external; storing `ArrayRef` beyond source container lifetime is unsafe.
- Initializer-list constructor is especially easy to misuse because it does not extend lifetime.
- `MutableArrayRef` inherits from `ArrayRef`; conversions are convenient but can obscure mutability expectations.

Study notes:
- This type is intentionally trivial and passed by value.
- The deleted assignment-from-temporary overloads are a defensive design against accidental dangling refs.
- If a function needs ownership, `ArrayRef` is the wrong abstraction.

## `sources/llvm-project/llvm/include/llvm/ADT/BitVector.h`
Purpose: dynamic bitset with efficient set-bit iteration, range operations, logical ops, and compact storage.

Important symbols/configuration:
- Stores `SmallVector<BitWord>` plus explicit bit `Size`; `BitWord` is `uintptr_t`, so implementation adapts to 32- or 64-bit hosts.
- `reference` proxy supports mutable `operator[]`.
- Rich search API: `find_first/next/prev`, unset-bit variants, range-restricted searches.
- Supports range `set/reset`, whole-vector bitwise ops, shifts, mask application, portable 32-bit mask helpers, and iterators over set bits.

Dependencies:
- Uses `ArrayRef`, `DenseMapInfo`, `iterator_range`, `MathExtras`, `SmallVector`.

Integration role:
- General-purpose sparse/dense flag tracking for analyses, register sets, liveness, CFG/dataflow bookkeeping, and compact masks.

Risks:
- Iterators over set bits are invalidated by `resize`/`reserve`.
- Shift operators assert `N <= Size`; unlike some bitset APIs, overshifting is not silently clamped.
- `DenseMapInfo` uses a special “invalid” tombstone encoding by mutating `Size`; code must not treat that state as a normal empty vector.
- Host word size affects storage granularity, though public semantics remain stable.

Study notes:
- The most important invariants are “unused high bits are always cleared” and “logical size is separate from storage capacity.”
- Search helpers and range set/reset are where most nontrivial logic lives.

## `sources/llvm-project/llvm/include/llvm/ADT/Bitfields.h`
Purpose: typed utilities for packing and unpacking fields inside unsigned integer storage without C++ bitfield layout ambiguity.

Important symbols/configuration:
- `Bitfield::Element<T, Offset, Size, MaxValue>` describes one packed field.
- `bitfields_details::Impl<Bitfield, StorageType>` computes masks, validates ranges, updates storage, and extracts values.
- Supports unsigned/signed integers, unsigned enums, and `bool`; enum max value must be supplied.
- Helpers `get`, `set`, `test`, `isOverlapping`, and `areContiguous`.

Dependencies:
- Uses `MathExtras` for masks and sign extension, plus standard type traits and limits.

Integration role:
- Useful for explicit ABI-stable layouts, packed metadata, instruction encoding/decoding, and compact tagged integers.

Risks:
- Storage type must be unsigned, enforced at compile time.
- Signed extraction relies on `SignExtend64`, so bitfield widths must fit supported assumptions.
- Runtime `assert` guards out-of-range values; release builds rely on callers respecting contracts.

Study notes:
- This is a safer, deterministic alternative to native C++ bitfields.
- The separation between public `Element` description and private `Impl` is the core pattern.

## `sources/llvm-project/llvm/include/llvm/ADT/BitmaskEnum.h`
Purpose: opt-in framework for treating enum types as typed bitmasks with overloaded bitwise operators.

Important symbols/configuration:
- `LLVM_MARK_AS_BITMASK_ENUM(LargestValue)` is the intrusive per-enum marker.
- `LLVM_DECLARE_ENUM_AS_BITMASK(Enum, LargestValue)` is the non-intrusive trait specialization form.
- `is_bitmask_enum` and `largest_bitmask_enum_bit` traits enable operator templates.
- `BitmaskEnumDetail` defines `~`, `|`, `&`, `^`, shifts, compound assignment, `!`, and `any`.
- `Mask<E>()` derives the legal mask from the next power of two above the largest enumerator.

Dependencies:
- Uses `STLForwardCompat`, `bit.h`, `MathExtras`, and type traits.

Integration role:
- Makes flag enums ergonomic across LLVM while preserving type safety and avoiding repetitive `static_cast`.
- Common in public/internal APIs that take option sets or feature masks.

Risks:
- All enum values must be non-negative and within the declared largest-bit envelope; assertions check this in `Underlying`.
- `LargestValue` must be the largest individual bit, not an arbitrary combined mask, or range checking/masking becomes misleading.
- ADL-based operator discovery requires `LLVM_ENABLE_BITMASK_ENUMS_IN_NAMESPACE()` outside `llvm`.

Study notes:
- The design is trait-driven and zero-runtime-cost.
- `BitWidth<E>` near the end exposes compile-time width of the declared bitmask space, which is useful when integrating with packed storage or serialization.
