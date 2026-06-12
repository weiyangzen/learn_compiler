# Chunk Research: chunk_b43ef3f60fef_0004

Source path: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`
Line range: 29776-39898

## Scope

This chunk is a middle slice of the preprocessed Stylo C++ test header used by rust-bindgen. It starts inside libstdc++ `num_get<_CharT, _InIter>::do_get(..., bool&)` boolalpha parsing, continues through numeric extraction/formatting helpers, `basic_ios`, `basic_ostream`, `basic_istream`, stream iterators, Mozilla utility headers pulled in by `nsTArray.h`, libm/cmath declarations and overloads, STL utility/algorithm helper declarations and heap/temp-buffer internals, and then most of libstdc++ `numeric_limits`. It ends inside `std::__detail::_Power_of_2` from `bits/uniform_int_dist.h`.

Most content is preprocessed system/library code rather than Stylo-specific declarations, but it becomes part of the bindgen parse surface because `stylo.hpp` includes Mozilla array/span/math infrastructure and the C++ standard library.

## APIs And Data Defined

- Libstdc++ locale and numeric I/O templates are visible at the start: `num_get::do_get` overloads for `float`, `double`, `long double`, and `void*&`; `num_put` helpers `_M_pad`, `_M_group_int`, `_M_insert_int`, `_M_group_float`, `_M_insert_float`; `num_put::do_put` overloads for `bool`, floating values, and `const void*`; `__pad::_S_pad`; and `std::__add_grouping`.
- `basic_ios<_CharT, _Traits>` is declared and partly defined, including state queries and mutators (`rdstate`, `clear`, `setstate`, `exceptions`, `good`, `eof`, `fail`, `bad`), stream association (`tie`, `rdbuf`), formatting (`copyfmt`, `fill`, `imbue`, `narrow`, `widen`), move/swap helpers, and locale facet caching.
- `basic_ostream<_CharT, _Traits>` is declared and implemented with formatted `operator<<` overloads, unformatted output (`put`, `write`, `flush`, `tellp`, `seekp`), sentry logic, character/string insertion helpers, and explicit instantiation declarations for `ostream`/`wostream`.
- `basic_istream<_CharT, _Traits>` and `basic_iostream<_CharT, _Traits>` are declared and implemented with formatted extraction, unformatted input (`get`, `getline`, `ignore`, `peek`, `read`, `readsome`, `putback`, `unget`, `sync`, `tellg`, `seekg`), sentry logic, `ws`, character/string extraction helpers, `_M_gcount`, and explicit instantiation declarations for `istream`/`wistream`.
- `std::istream_iterator` and `std::ostream_iterator` expose stream-backed input/output iterator adapters.
- Mozilla APIs introduced by `nsTArray.h` dependencies include `mozilla::ArrayIterator<Element, ArrayType>`, `BinarySearchIf`, `BinarySearch`, `detail::BinarySearchDefaultComparator`, `MallocSizeOf`, `MozMallocSizeOf`, `ReverseIterator`, `detail::IteratorRange`, `Reversed`, `Array<T, Length>` including the zero-length specialization, `BitwiseCast`, bounds-checking machinery, `AssertedCast`, and `ReleaseAssertedCast`.
- Mozilla math helpers include `EuclidGCD`, `EuclidLCM`, `DeprecatedAbs`, `Abs`, count-leading/trailing-zero and population-count wrappers, `CeilingLog2`, `FloorLog2`, `RoundUpPow2`, `RotateLeft`, `RotateRight`, `IsPowerOfTwo`, and integral `Clamp`.
- C/libstdc++ math APIs are declared or wrapped: C `math.h` declarations for double/float/long double variants, plus `std::` overloads and templates for common functions such as `abs`, `acos`, `asin`, `atan`, `cos`, `sin`, `tan`, `exp`, `log`, `pow`, `sqrt`, `fabs`, classification helpers, rounding functions, `fma`, `nextafter`, `remainder`, and related integer-promotion templates.
- Standard utility/algorithm surface includes `std::rel_ops`, tuple/pair support (`tuple_size`, `tuple_element`, `get`, `integer_sequence`, `index_sequence`), `exchange`, many algorithm forward declarations, heap algorithms (`push_heap`, `pop_heap`, `make_heap`, `sort_heap`, `is_heap`, `is_heap_until`), object construction/destruction helpers, temporary-buffer allocation helpers, and `_Temporary_buffer`.
- `std::numeric_limits` is defined for the primary template, cv-qualified forwarding forms, and specializations visible in this chunk: `bool`, character types, signed/unsigned integer types through `long long`, and floating types `float`, `double`, `long double`. The chunk also defines `float_round_style`, `float_denorm_style`, and `__numeric_limits_base`.

## Control Flow

- The opening boolalpha parser compares input characters against locale-specific true/false names, advances until one candidate fails or completes, then writes `__v` and `__err` according to match, ambiguity, and EOF state.
- Numeric extraction for floating types delegates token collection to `_M_extract_float`, conversion to `std::__convert_to_v`, and adds `eofbit` if the iterator reaches the end. Pointer extraction temporarily forces hexadecimal basefield, calls `_M_extract_int`, restores flags, and casts the integer to `void*`.
- Numeric insertion flows through `_M_insert_int` or `_M_insert_float`: gather locale punctuation facets, format into stack buffers via `__int_to_char` or `std::__convert_from_v`, optionally add grouping, signs, base prefixes, decimal-point widening, padding, clear width, and write via `std::__write`.
- Stream sentries mediate formatted/unformatted I/O. Output sentry flushes a tied stream and checks state before operations; input sentry flushes ties and optionally skips whitespace. Most stream operations catch exceptions, translate failures to `badbit`/`failbit`/`eofbit`, preserve forced unwinding, and then call `setstate`.
- `basic_istream` unformatted operations use streambuf primitives (`sgetc`, `snextc`, `sbumpc`, `sgetn`, `sputbackc`, `sungetc`, `pubseekoff`, `pubseekpos`) and maintain `_M_gcount`. `ignore` has special handling for `streamsize` max to avoid count overflow.
- Mozilla `BinarySearchIf` runs an iterative binary search over `[aBegin, aEnd)`, calling a comparator that returns negative/zero/positive and reporting either the match index or insertion point.
- Mozilla iterator adapters are thin index/current-pointer state machines. `ArrayIterator` dereferences via `ArrayType::ElementAt`; `ReverseIterator` dereferences the preceding iterator and reverses comparison/increment direction.
- Mozilla math helpers are mostly straight-line wrappers, but `EuclidGCD` loops by repeated subtraction, `Clamp` branches against min/max, log helpers dispatch by `sizeof(T)`, and rotate helpers combine shifts under unsigned-type assertions.
- STL heap routines implement the usual sift-up/sift-down control flow over random-access iterators, moving values through holes and comparing via libstdc++ iterator comparator adapters. Temporary-buffer helpers repeatedly halve allocation size on failure and use cleanup paths on construction exceptions.
- The range ends after `_Power_of_2` computes `((x - 1) & x) == 0`; the enclosing random distribution API that uses it is outside this chunk.

## State And Data Effects

- Stream state is the dominant mutable state: `ios_base::_M_streambuf_state`, `_M_exception`, width/precision/flags, locale caches (`_M_ctype`, `_M_num_put`, `_M_num_get`), tied streams, fill character cache, streambuf pointers, and input `_M_gcount`.
- Locale-dependent caches and facets influence parsing/formatting without being owned by this chunk. Numeric code reads `numpunct` atoms, decimal points, thousands separators, grouping rules, bool names, and `ctype` widen/narrow/space classification.
- Streambuf-backed operations read from or write to external buffers through virtual streambuf APIs and can indirectly flush tied streams or sync buffers.
- Mozilla container/iterator helpers store only lightweight pointer/index/current-iterator state, but depend on the lifetime and bounds of the underlying arrays/ranges.
- `Array<T, Length>` owns fixed inline storage. Its zero-length specialization deliberately crashes on indexing through preprocessed `MOZ_CRASH`/abort code.
- Cast helpers do not mutate external state unless a release assertion fails, in which case they annotate a crash reason and abort.
- Math and `numeric_limits` content is mostly compile-time constants, inline wrappers, or external function declarations; runtime side effects are limited to libm calls and floating-point environment behavior outside this header's control.
- Temporary-buffer helpers allocate and deallocate raw memory with `::operator new(..., std::nothrow)` and `::operator delete(..., std::nothrow)`, construct objects with placement new, and destroy them on cleanup.

## Dependencies

- This chunk depends heavily on libstdc++ 6.3.1 headers: `bits/locale_facets.tcc`, `bits/basic_ios.h`, `bits/basic_ios.tcc`, `ostream`, `bits/ostream.tcc`, `istream`, `bits/istream.tcc`, `bits/stream_iterator.h`, `cmath`, `utility`, `bits/stl_relops.h`, `bits/algorithmfwd.h`, `bits/stl_heap.h`, `bits/stl_construct.h`, `bits/stl_tempbuf.h`, `limits`, and the start of `bits/uniform_int_dist.h`.
- It also depends on glibc/clang system headers: `math.h`, `bits/mathcalls.h`, `bits/mathdef.h`, `stddef.h`, and GCC/Clang builtins such as `__builtin_clz`, `__builtin_ctz`, `__builtin_popcount`, `__builtin_huge_val*`, `__builtin_nan*`, and libstdc++ internal traits/promoters.
- Mozilla dependencies include type-trait and assertion machinery visible from earlier chunks: `RemoveReference`, `DeclVal`, `Forward`, `EnableIf`, `FalseType`, `TrueType`, `IsUnsigned`, `IsSigned`, `IsIntegral`, `AnnotateMozCrashReason`, and assertion-condition helpers.
- `ArrayIterator` requires `ArrayType` to provide `index_type` and `ElementAt`. `BinarySearch` requires random-access `operator[]` and a monotonic comparator contract. `Reversed` requires `rbegin`/`rend` on the input range.
- Stream code relies on declarations and definitions from earlier chunks for `ios_base`, `locale`, `ctype`, `num_get`, `num_put`, streambuf types, iterator tags, character traits, exception helpers, and allocator/iterator traits.

## Risks And Invariants

- The chunk is not a standalone translation unit. It starts inside `num_get::do_get(bool&)` and ends inside `std::__detail`, so syntax and semantic interpretation require adjacent chunks.
- Many preprocessed `do { } while (0);` statements are erased assertion macros. They hide original source assertions, so risk assessment must infer intended preconditions from surrounding code rather than from readable macro names.
- `__builtin_clz`/`ctz` wrappers are undefined for zero; the public Mozilla wrappers show empty preprocessed assertions before calling them. Callers must preserve the nonzero invariant even though the assertion text is lost here.
- `EuclidGCD` uses repeated subtraction and assumes positive, nonzero inputs. Zero or very large skewed values can hang or perform poorly; the original assertions are erased in this preprocessed view.
- `RotateLeft` and `RotateRight` assume unsigned values and a valid nonzero shift strictly smaller than the bit width. The erased assertions are important because shifting by the width is undefined.
- `Abs` for signed integer minimum values relies on unsigned two's-complement-style conversion to avoid signed overflow; consumers must expect unsigned return types for integral inputs.
- Stream methods have strong exception-state invariants: forced unwinding must be rethrown, ordinary exceptions generally set `badbit`/`failbit`, and `exceptions()` can cause `setstate`/`clear` to throw. Bindgen may see these as large template surfaces even if tests only care about downstream Mozilla types.
- `ArrayIterator::operator==` compares only indexes, not array identity. That is intentional for matching begin/end from the same array, but comparing iterators from different arrays can give misleading equality.
- `Array<T, 0>::operator[]` aborts and does not return despite having a reference return type. Bindgen or static analysis should not treat it as a normal accessor.
- `BitwiseCast` uses a union-based type pun in this old Mozilla snapshot; modern strict-aliasing expectations may differ, but this preprocessed test fixture preserves the historical implementation.
- `ReleaseAssertedCast` depends on `detail::IsInBounds<From, To>`; non-integral conversions are not visibly handled by the `BoundsChecker` specialization in this chunk.
- `numeric_limits` constants are platform/compiler-specific. The visible values encode x86_64/GCC/libstdc++ assumptions such as 64-bit `long`, 64-bit `long double` precision with x87-style exponent range, signedness of `char`/`wchar_t`, and IEC559 floating support.

## Unresolved Cross-Chunk References

- Lines before 29776 contain the beginning of `num_get::do_get(bool&)`, prior numeric extraction helpers, the definitions of `num_get`, `num_put`, `__numpunct_cache`, locale types, stream iterator types, and many libstdc++ internals used here.
- Lines after 39898 contain the remainder of `_Power_of_2`, the full `uniform_int_distribution` declaration/implementation, and any later `nsTArray`/Stylo-relevant declarations.
- Mozilla trait/assertion primitives such as `RemoveReference`, `EnableIf`, `IsUnsigned`, `IsIntegral`, `DeclVal`, `AnnotateMozCrashReason`, and assertion macros are referenced but defined in other chunks.
- `nsTArray.h` itself is only partially visible through its included dependencies in this chunk. The main `nsTArray` class, its storage header, allocator policies, `ElementAt`, and memory reporting methods are outside this range.
- The original, unpreprocessed Mozilla headers would be needed to recover assertion messages and macro names that appear here only as empty loops or expanded crash/abort expressions.
- Bindgen behavior for these declarations depends on command-line allowlists/blocklists and C++ parsing configuration outside this chunk; this report only covers the source surface visible in the requested line range.
