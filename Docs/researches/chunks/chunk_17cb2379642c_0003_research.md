# Chunk Research: chunk_17cb2379642c_0003

Source path: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`
Line range: 19845-29775

## Scope

This chunk is preprocessed C++ standard-library material embedded in `stylo.hpp`. It spans the tail of `bits/stl_function.h`, old binders, `initializer_list`, range access helpers, allocator traits, nearly all visible declaration and implementation material for C++11 `basic_string`, locale classes and facets, `system_error`, `ios_base`, `streambuf`, stream buffer iterators, and the beginning of numeric locale extraction implementation.

## APIs and Types

- Function adaptors in `std`: `binary_negate`, `not2`, `pointer_to_unary_function`, `pointer_to_binary_function`, `ptr_fun`, `_Identity`, `_Select1st`, `_Select2nd`, member-function adaptors `mem_fun_t`, `const_mem_fun_t`, `mem_fun_ref_t`, `const_mem_fun_ref_t`, `mem_fun1_t`, `const_mem_fun1_t`, `mem_fun1_ref_t`, `const_mem_fun1_ref_t`, and factory overloads `mem_fun`/`mem_fun_ref`.
- Deprecated `std::binder1st`, `std::binder2nd`, `bind1st`, and `bind2nd` from `backward/binders.h`.
- `std::initializer_list` plus `std::begin`/`std::end` overloads for initializer lists, containers, arrays, valarrays, and `rbegin`/`rend`/`c*`/`cr*` range helpers.
- `std::allocator_traits` and `__gnu_cxx::__alloc_traits`, including rebind support, propagation traits, `allocate`, `deallocate`, `construct`, `destroy`, `max_size`, allocator copy/move/swap helpers, and copy-insertability checks.
- `std::__cxx11::basic_string<_CharT, _Traits, _Alloc>` with typedefs, local-buffer storage, allocator hider, constructors, assignment, iterators, capacity APIs, element access, append/assign/insert/erase/replace, copy, swap, data access, search, substring, and compare APIs.
- Free `basic_string` APIs: `operator+`, relational operators, `swap`, stream insertion/extraction declarations, `getline`, `stoi`/`stol`/`stoul`/`stoll`/`stoull`, `stof`/`stod`/`stold`, `to_string`, wide-string equivalents, `hash<string>`/`hash<wstring>`/`hash<u16string>`/`hash<u32string>`, and string literal `operator""s`.
- Hashing primitives: `_Hash_bytes`, `_Fnv_hash_bytes`, `std::hash` primary/enum/pointer/scalar specializations, `_Hash_impl`, `_Fnv_hash_impl`, floating hash specializations, and `__is_fast_hash`.
- Locale infrastructure: `std::locale`, nested `facet`, `id`, and `_Impl`, `has_facet`, `use_facet`, `collate`, `collate_byname`, and locale comparison by collating `basic_string` ranges.
- Error APIs: POSIX-backed `std::errc`, standard exception classes from `stdexcept`, `error_category`, `error_code`, `error_condition`, `system_error`, `io_errc`, `iostream_category`, and `ios_base::failure`.
- I/O state APIs: `ios_base` format/open/state/seek enums, bitwise enum operators, state constants, callbacks, extensible `iword`/`pword`, locale access, width/precision/flags APIs, and manipulators such as `boolalpha`, `hex`, `fixed`, `hexfloat`, and `defaultfloat`.
- Stream buffering APIs: `basic_streambuf`, `xsgetn`, `xsputn`, `__copy_streambufs_eof`, `__copy_streambufs`, `istreambuf_iterator`, `ostreambuf_iterator`, optimized copy/move/find helpers for char stream buffer iterators.
- Locale facet APIs: C and wide-character classification imports, `ctype_base`, `__ctype_abstract_base`, generic `ctype`, specializations for `char` and `wchar_t`, `ctype_byname`, `__num_base`, `numpunct`, `numpunct_byname`, `num_get`, `num_put`, character classification wrappers using `use_facet`, `__numpunct_cache`, `__use_cache`, `__verify_grouping`, and partial numeric extraction implementations.

## Control Flow

- Function-adaptor classes store callable or member-function pointers and dispatch through `operator()`. Binder classes partially apply the first or second argument and forward to stored binary operations.
- `allocator_traits` uses SFINAE/detected-type helpers to select allocator-provided members when available and fall back to placement new, direct destructor calls, calculated `max_size`, and allocator copy selection otherwise.
- `basic_string` centers control flow on `_M_data`, `_M_length`, `_M_capacity`, `_M_set_length`, `_M_is_local`, `_M_create`, `_M_dispose`, and `_M_destroy`. Public methods perform bounds/length checks and funnel mutations into `_M_construct`, `_M_assign`, `_M_mutate`, `_M_erase`, `_M_replace_aux`, `_M_replace`, and `_M_append`.
- `basic_string` constructors initialize the local buffer first, then either copy into the small-string buffer or allocate through `_M_create`; move construction/assignment steals heap storage when allocator rules permit and otherwise copies.
- `basic_string::swap` has separate branches for local/local, local/heap, heap/local, and heap/heap storage and updates length/capacity after pointer/buffer exchange.
- String searching is implemented with direct loops over `_M_data()` and `traits_type::find`/`compare`; replacement handles self-overlap by checking `_M_disjunct` and by choosing between move/copy paths.
- Stream extraction into `basic_string` creates sentries, reads from `rdbuf()` via `sgetc`/`snextc`, appends buffered characters, and sets `eofbit`, `failbit`, or `badbit` based on EOF, no extraction, and exceptions.
- Locale objects reference shared `_Impl` instances. Facets and locale implementations are manually reference-counted with atomic add/exchange helpers. `has_facet` and `use_facet` index the locale facet table by facet id and use `dynamic_cast`.
- `collate` delegates public comparison/transform/hash to virtual `do_*` methods. The default template implementation builds temporary strings, walks null-separated segments, resizes transform buffers as needed, and hashes by rotating/accumulating characters.
- `error_code`/`error_condition` comparisons delegate category equivalence and category pointer ordering. `system_error` builds runtime-error messages from error code/category strings.
- `ios_base` stores formatting flags, stream state, callbacks, per-stream word arrays, and locale. Manipulators mutate these flags through `setf` and `unsetf`.
- `basic_streambuf` public `s*`/`pub*` methods use get/put pointer windows first and call virtual fallback hooks (`underflow`, `uflow`, `overflow`, `xsgetn`, `xsputn`, `seek*`, `sync`) when the buffer is empty/full or operation-specific behavior is needed.
- `istreambuf_iterator` lazily caches one character in `_M_c`; EOF detection can null out `_M_sbuf`. `ostreambuf_iterator` records write failure once `sputc`/`sputn` returns EOF or a short write.
- Numeric extraction uses `__numpunct_cache` and `ctype` widened atom tables. `_M_extract_float` recognizes optional sign, leading zeros, decimal points, exponents, grouping separators, and verifies grouping. `_M_extract_int` selects base from `ios_base::basefield`, handles sign and `0`/`0x` prefixes, accumulates in an unsigned type with overflow checks, verifies grouping, and updates `iostate`.
- The range ends inside `num_get::do_get(bool&)`; only the non-`boolalpha` branch and the start of the `boolalpha` setup are visible.

## State and Data

- `basic_string` state includes `_M_dataplus._M_p`, `_M_string_length`, a union of `_M_local_buf` and `_M_allocated_capacity`, and allocator state inherited by `_Alloc_hider`.
- `allocator_traits` state is purely type-level/static; allocator propagation decisions depend on allocator trait typedefs and boolean constants.
- `locale` owns `_M_impl`; `locale::_Impl` owns facet arrays, cache arrays, locale names, refcounts, and category/facet id tables. `locale::facet` owns a refcount and static C-locale state.
- `collate` stores `_M_c_locale_collate`; `ctype<char>` stores C locale, delete flag, conversion tables, classification table, and mutable narrow/widen caches; `ctype<wchar_t>` stores C locale, conversion masks, and narrow/widen caches.
- `error_code` and `error_condition` store integer values plus category pointers. `system_error` stores an `error_code` in addition to inherited message state.
- `ios_base` stores precision, width, flags, exception and streambuf states, callback list, extensible word storage, and current locale.
- `basic_streambuf` stores get-area pointers (`_M_in_beg`, `_M_in_cur`, `_M_in_end`), put-area pointers (`_M_out_beg`, `_M_out_cur`, `_M_out_end`), and buffer locale.
- `__numpunct_cache` stores grouping bytes, true/false names, decimal/thousands separators, widened atom tables for parsing/formatting, and allocation ownership flag.
- Numeric extraction local state tracks EOF, sign, found mantissa/zero/decimal/exponent, separator positions, grouping bytes, overflow/failure, selected base, and accumulated result.

## Dependencies

- This chunk depends heavily on earlier standard-library declarations in previous chunks: `unary_function`, `binary_function`, iterator categories, `reverse_iterator`, `iterator_traits`, type traits (`is_same`, `enable_if`, `is_empty`, `underlying_type`, `is_constructible`, etc.), `pointer_traits`, `allocator`, `char_traits`, `basic_istream`, `basic_ostream`, `basic_ios`, stream typedefs, exception base classes, and C locale typedefs.
- It imports or exposes C/POSIX APIs and constants from `stdio.h`, `errno.h`, `wchar.h`, `wctype.h`, and platform errno values.
- Memory and exception behavior relies on `std::forward`, `std::move`, placement new, `__throw_*` helpers, `__cxxabiv1::__forced_unwind`, `__builtin_*` intrinsics, and libstdc++ atomic helpers in `__gnu_cxx`.
- Locale and numeric parsing depend on `numpunct`, `ctype`, `use_facet`, `__verify_grouping`, `__numeric_traits`, and stream flags from `ios_base`.
- Later chunks are needed for the remainder of `locale_facets.tcc`, complete `num_get`/`num_put` behavior, `basic_ios`, and any Mozilla/Stylo-specific declarations after the included standard headers.

## Risks and Bindgen Relevance

- The chunk contains extensive templates, partial specializations, inline namespaces, ABI tags, visibility attributes, deleted functions, defaulted functions, deprecated attributes, constexpr/noexcept, and GCC builtins. These are common stressors for C++ parsing and bindgen filtering.
- `basic_string`, locale facets, and stream classes expose many private/protected fields and virtual methods; layout-sensitive binding generation must account for unions, inherited allocator state, reference-counted internals, and platform-specific typedef sizes.
- Many APIs are declarations or templates that are not intended to be bound directly for FFI. Emitting bindings for libstdc++ internals can cause large, unstable, implementation-specific output.
- Several functions manipulate raw pointers and allocate manually; exception paths clean up state explicitly. Any generated representation that treats these as plain PODs would be unsafe.
- Platform-specific errno values, ctype masks, locale internals, and libstdc++ ABI tags make this chunk non-portable across standard-library versions and targets.
- The source is preprocessed, so line markers point to libstdc++ and system headers rather than original project-authored declarations. Research consumers should distinguish these standard-library artifacts from actual `stylo.hpp` domain APIs.

## Unresolved Cross-Chunk References

- The chunk begins mid-definition after a previous chunk's `binary_negate` context; earlier declarations for `unary_function`, `binary_function`, predicate adaptors, iterator primitives, stream forward declarations, and many type traits are outside this range.
- `basic_string` declarations begin here but depend on constructors, helpers, traits, stream types, and exception utilities declared earlier. Some free function declarations are visible before their `.tcc` definitions, while other overloads/specializations are only declared here and defined elsewhere.
- `locale_facets.h` declarations for `numpunct` and `num_get` are partially truncated in the viewed output but occur within this chunk; their surrounding definitions may continue beyond the summarized visible segments and should be reconciled in adjacent chunk reports.
- The final visible code stops inside `num_get::do_get(bool&)` after initializing `boolalpha` parsing state (`__testf`, `__testt`, `__donef`, `__donet`). The loop comparing input to localized true/false names, final state updates, and subsequent numeric extraction overloads continue in the next chunk.
- Later `basic_ios` and iostream class definitions are included after this point; this chunk only reaches `basic_ios.h` indirectly before expanding locale facets.
