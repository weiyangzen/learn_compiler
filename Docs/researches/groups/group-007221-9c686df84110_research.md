## `sources/llvm-project/llvm/unittests/ADT/APIntTest.cpp`
- Purpose: exhaustive unit coverage for `llvm::APInt` and `llvm::APIntOps`; this is the main behavioral spec for arbitrary-precision integer semantics in LLVM ADT.
- Important symbols: hundreds of `TEST(APIntTest, ...)` cases cover constructors, signed/unsigned comparisons, shifts/rotates, parsing/formatting, saturation, overflow-reporting ops (`umul_ov`, `smul_ov`, `sfloordiv_ov`), division/remainder helpers, bitfield mutation/extraction, `DenseMap` hashing behavior, zero-width integers, and advanced helpers like `ScaleBitMask`, `SolveQuadraticEquationWrap`, `GetMostSignificantDifferentBit`, `fshl/fshr`, carryless multiply, `sqrt`, `GreatestCommonDivisor`, and high-half / extended multiply.
- Dependencies: `llvm/ADT/APInt.h` plus `ArrayRef`, `DenseMap`, `SmallString`, `Twine`, `Alignment`, `gtest`; some tests also depend on debug-only death checks and config macros like `EXPENSIVE_CHECKS`, `NDEBUG`, `GTEST_HAS_DEATH_TEST`.
- Integration role: validates both public API contracts and low-level implementation details such as raw storage reuse for rvalue operators, multiword behavior, sign-extension/truncation rules, and corner cases around bitwidth 0/1 and widths above 64/128/256.
- Risks: because coverage is extremely broad, failures here can come from subtle representation invariants rather than user-visible regressions; several tests intentionally encode wraparound behavior that may surprise non-LLVM users; death tests only exercise debug builds.
- Study notes: good entry points are `rvalue_arithmetic`, `divrem_big*`, `ZeroWidth`, `SaturatingMath`, `Rotate`, and `fromString`/`toString`; together they show the intended semantics for storage ownership, arithmetic modulo bitwidth, and string conversion.

## `sources/llvm-project/llvm/unittests/ADT/APSIntTest.cpp`
- Purpose: unit tests for `llvm::APSInt`, the signedness-carrying wrapper around `APInt`.
- Important symbols: `MoveTest`, `get`, `getUnsigned`, `isRepresentableByInt64`, `getExtValue`, `tryExtValue`, `compareValues`, string construction, signed/unsigned high-bit classification, and debug-only bad-string death tests.
- Dependencies: `llvm/ADT/APSInt.h` and `gtest`; behavior is layered directly on `APInt`.
- Integration role: specifies how `APSInt` preserves or changes signedness during copy/move, string parsing, numeric extraction, and cross-signed comparison where width and signedness differ.
- Risks: mixed-sign comparison is easy to get wrong; this file explicitly treats signedness as part of the value model, not just presentation. `getExtValue`/`tryExtValue` tests also highlight truncation/representability boundaries.
- Study notes: `compareValues` is the most important section if researching semantic differences from plain `APInt`; `SignedHighBit` vs `UnsignedHighBit` shows how identical bit patterns are interpreted differently.

## `sources/llvm-project/llvm/unittests/ADT/AnyTest.cpp`
- Purpose: validates LLVM’s `llvm::Any` type-erased value container.
- Important symbols: tests for default/copy/move construction and assignment, successful `any_cast` by value/pointer/reference, move/copy counting via `TestType`, and debug-only death tests for invalid casts.
- Dependencies: `llvm/ADT/Any.h`, `gtest`, and standard library support like `<cstdlib>`.
- Integration role: acts as the behavioral contract for `Any` ownership and cast semantics, especially moved-from state and reference/pointer casts that allow mutation of stored objects.
- Risks: invalid cast behavior is only asserted in debug builds; rvalue `any_cast` intentionally moves the stored value, so misuse can create subtle lifetime/ownership assumptions.
- Study notes: `CopiesAndMoves` is the clearest summary of cost model; `GoodAnyCast` shows the supported cast surface area.

## `sources/llvm-project/llvm/unittests/ADT/ArrayRefTest.cpp`
- Purpose: tests `ArrayRef` and `MutableArrayRef` as lightweight non-owning contiguous views.
- Important symbols/configuration: extensive `static_assert`s constrain conversion rules, assignment safety, iterator-range construction, pointer cv-qualification behavior, trivial copyability, deduction guides, and optional `std::span` interoperability under `__cpp_lib_span`. Runtime tests cover slicing, consume/drop/take helpers, allocator-backed copy, comparisons, initializer lists, and container/array conversions.
- Dependencies: `llvm/ADT/ArrayRef.h`, `llvm/Support/Allocator.h`, `gtest`, STL containers, feature-test macros, and optionally `<span>`.
- Integration role: this file is effectively the compatibility matrix for how `ArrayRef` can bind to arrays, vectors, `SmallVector`, iterator ranges, initializer lists, and spans without violating lifetime or const-correctness rules.
- Risks: lifetime remains external; tests explicitly prevent some dangerous constructions but cannot prevent misuse of temporaries beyond what the API encodes. There is also a disabled UB-oriented test (`DISABLED_SizeTSizedOperations`) documenting pointer arithmetic limits.
- Study notes: the top-level `static_assert`s are high-signal and worth reading first; the deduction-guide and span sections define most modern interoperability expectations.

## `sources/llvm-project/llvm/unittests/ADT/BitFieldsTest.cpp`
- Purpose: validates `llvm::Bitfield` helpers for packing typed fields into integer storage.
- Important symbols: `Bitfield::Element<T, Offset, Width, Max>`, `Bitfield::set/get/test`, overlap/contiguity traits, enum and enum-class support, signed-field encoding, and debug-only range/value validation.
- Dependencies: `llvm/ADT/Bitfields.h` and `gtest`.
- Integration role: specifies both compile-time layout metadata and runtime encoding/decoding rules for packed bitfield storage across `uint8_t` and `uint64_t`.
- Risks: signed subword interpretation is subtle; enum support requires unsigned underlying types plus explicit max enumerator; debug-only checks mean some invalid-value protections may compile away in release builds.
- Study notes: `Example` is a compact tutorial for the API; `isOverlapping` and `areContiguous` show the template metaprogramming utilities beyond simple get/set.

## `sources/llvm-project/llvm/unittests/ADT/BitTest.cpp`
- Purpose: tests the generic bit-manipulation utilities in `llvm/ADT/bit.h`.
- Important symbols: `bit_cast`, `byteswap`, `has_single_bit`, `bit_floor`, `bit_ceil`, `bit_width`, `bit_width_constexpr`, `bit_ceil_constexpr`, `countr_zero_constexpr`, `countl_zero`, `countr_zero`, `countl_one`, `countr_one`, `popcount`, `rotl`, `rotr`.
- Dependencies: `llvm/ADT/bit.h`, `gtest`, fixed-width integer headers.
- Integration role: this is the functional testbed for LLVM’s `<bit>`-style portability layer, covering both runtime and constexpr implementations over multiple integer widths and signed/unsigned forms.
- Risks: these helpers are foundational; mistakes here would fan out widely into codegen, containers, and numerical utilities. Rotation tests also lock in normalization of large and negative shift counts.
- Study notes: the constexpr tests are especially useful because they reveal which APIs are intended for compile-time use, not just runtime wrappers around intrinsics.

## `sources/llvm-project/llvm/unittests/ADT/BitVectorTest.cpp`
- Purpose: shared test suite for both `BitVector` and `SmallBitVector`, exercising dense dynamic bitset behavior across small- and heap-backed representations.
- Important symbols: typed fixture `BitVectorTest<TypeParam>`, search APIs (`find_first/last/next/prev`, unset variants, range-restricted variants), bitwise compound ops, subset/common tests, shift operators, range set/reset, iterators including bidirectional and reverse traversal, `DenseSet` integration, `apply`, push/pop back, move/copy, and mixed big/small-mode cases.
- Dependencies: `llvm/ADT/BitVector.h`, `DenseSet`, `STLExtras`, `SmallBitVector`, `gtest`.
- Integration role: defines the semantic parity expected between `BitVector` and `SmallBitVector`, while also documenting known behavioral divergence in some mixed-size compound operations via commented `FIXME`s.
- Risks: representation-dependent behavior matters here; the file explicitly checks small-mode assumptions and notes discrepancies between the two types. Iterator decrement edge cases and size propagation across mixed operations are especially sensitive.
- Study notes: `TrivialOperation`, `SimpleFindOps*`, `MixedBigSmall`, and `Iterators` are the best overview sections. The `FIXME` comments are important if investigating compatibility bugs.

## `sources/llvm-project/llvm/unittests/ADT/BitmaskEnumTest.cpp`
- Purpose: tests LLVM helpers that enable bitmask-style operators for enums.
- Important symbols/configuration: `LLVM_MARK_AS_BITMASK_ENUM`, `LLVM_DECLARE_ENUM_AS_BITMASK`, trait checks `is_bitmask_enum` and `largest_bitmask_enum_bit`, and operator coverage for `|`, `&`, `^`, `~`, shifts, boolean-not, compound assignments, scoped enums, nested enums, and namespace-scoped enums.
- Dependencies: `llvm/ADT/BitmaskEnum.h` and `gtest`.
- Integration role: specifies the opt-in model for enum bitmask support and confirms operators work in constant expressions and across unscoped/scoped/nested enum declarations.
- Risks: the operator set is enabled only for marked enums; the “largest bit” marker constrains `~` semantics, so incorrect marker values would produce wrong masks.
- Study notes: compare the two enablement styles in this file: inline marker macro on the enum versus out-of-line `LLVM_DECLARE_ENUM_AS_BITMASK`.

## `sources/llvm-project/llvm/unittests/ADT/BitsetTest.cpp`
- Purpose: tests `llvm::Bitset<NumBits>`, a fixed-size compile-time bitset abstraction.
- Important symbols: `TestBitsetUInt64Array` helper for verifying raw-array construction and storage size, plus tests for `set/reset/flip/test`, `operator[]`, `any/all/none`, comparisons, bitwise operators and their compound forms, and extensive `static_assert` coverage across multiple widths.
- Dependencies: `llvm/ADT/Bitset.h` and `gtest`.
- Integration role: validates both semantic behavior and ABI-relevant storage sizing, including differences in `uintptr_t` width on 32-bit vs 64-bit targets.
- Risks: storage-size expectations are architecture-sensitive by design; changing internal packing would break these tests. Cross-word widths like 33, 65, 96, 128 are deliberate edge cases.
- Study notes: the subclass helper is worth attention because it exposes the intended constructor/storage contract, not just user-facing bit operations.

## `sources/llvm-project/llvm/unittests/ADT/BreadthFirstIteratorTest.cpp`
- Purpose: tests breadth-first graph traversal iterator utilities.
- Important symbols: `bf_iterator<Graph<4>>`, `bf_begin`, `bf_end`, `getLevel`, forward-iterator trait assertions, and multi-pass safety checks using the internal visited-set behavior.
- Dependencies: `llvm/ADT/BreadthFirstIterator.h`, local `TestGraph.h`, `gtest`, and STL type-traits/iterator utilities.
- Integration role: verifies BFS ordering, level tracking, cycle handling, forward-iterator category compliance, and that copied iterators remain safe for multiple passes.
- Risks: traversal state ownership is subtle for graph iterators; `MultiPassSafeWithInternalSet` specifically guards against shared mutable visitation state breaking forward-iterator expectations.
- Study notes: `Cycle` and `MultiPassSafeWithInternalSet` are the most informative tests for iterator correctness beyond simple order checking.

## `sources/llvm-project/llvm/unittests/ADT/BumpPtrListTest.cpp`
- Purpose: tests `BumpPtrList` / allocator-backed intrusive list behavior from `AllocatorList.h`.
- Important symbols: helper structs `CountsDestructors`, `MoveOnly`, `EmplaceOnly`; operations tested include push/pop front/back, emplacement, swap across allocator lifetimes, clear, move/copy assignment, destructor invocation, and `resetAlloc`.
- Dependencies: `llvm/ADT/AllocatorList.h`, `llvm/ADT/STLExtras.h`, and `gtest`.
- Integration role: validates that list element lifetime management works correctly with bump-pointer allocation, including non-copyable and move-only element types and allocator reset constraints.
- Risks: allocator ownership and object destruction are the sensitive parts; `swap` intentionally crosses list lifetime scopes, and `resetAlloc` is only valid when empty, with a debug death test for misuse.
- Study notes: `swap`, `clear`, `moveCallsDestructors`, and `resetAlloc` best capture the nontrivial semantics; this file is more about allocator/lifetime guarantees than list algorithms.

## `sources/llvm-project/llvm/unittests/ADT/CMakeLists.txt`
- Purpose: build definition for the LLVM ADT unit test target.
- Important configuration: sets `LLVM_LINK_COMPONENTS` to `Support`; defines `add_llvm_unittest(ADTTests ...)` with a long manifest of ADT-related test sources including all files above; links `LLVMTestingSupport`; adds dependency on generated target `intrinsics_gen`.
- Dependencies: CMake macros from LLVM’s build system, `LLVMTestingSupport`, and the `Support` component.
- Integration role: this is the aggregation point that turns individual test translation units into the `ADTTests` binary and ensures generated intrinsics exist before build/test execution.
- Risks: target membership here controls whether tests are built at all; link-component or dependency mistakes would surface as unresolved symbols or ordering/build failures rather than source-level test regressions.
- Study notes: for repository-subset research, this file is the authoritative source for which ADT unit tests participate in the `ADTTests` executable and what they link against.
