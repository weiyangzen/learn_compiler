# Chunk Research: chunk_6b4ab67635ce_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/ia64-linux-gnu/baseline_symbols.txt`
Line range: 1-3513

## Purpose And Format

This chunk is the first 3513 lines of the IA-64 GNU/Linux libstdc++ post-baseline ABI symbol list. It is data consumed by the libstdc++ testsuite ABI checker, not executable C++ source. Every visible entry in this range is a `FUNC:` record naming one exported function symbol and its symbol version. There are no `OBJECT:` or `TLS:` records in this chunk.

The records use Itanium C++ ABI mangled names followed by ELF symbol-version annotations. Most entries use default-version syntax with `@@`, while 27 visible entries use non-default single-`@` aliases. The chunk therefore preserves both the symbol identity and whether a version is the default implementation selected by linkers.

## Visible API Surface

The range contains 3513 function exports: 3430 under `GLIBCXX_*` versions, 83 under `CXXABI_*` versions, and no data-object exports. Version coverage visible in this chunk spans old baseline versions such as `GLIBCXX_3.4` through current additions up to `GLIBCXX_3.4.35`, plus `CXXABI_1.3` through `CXXABI_1.3.17`. The largest visible groups are `GLIBCXX_3.4` with 1584 entries, `GLIBCXX_3.4.21` with 919 entries, and `GLIBCXX_3.4.26` with 368 entries.

The beginning of the chunk exposes module and transactional-memory related entries, including `std` and `std.compat` module initializers at `GLIBCXX_3.4.35`, transaction clones for standard exceptions, and `CXXABI_1.3.10` transaction clones for `std::exception` and `std::bad_exception` methods. It then lists C++ ABI RTTI support destructors for `__cxxabiv1` type-info classes, including array, enum, class, pointer, function, single-inheritance, virtual-multiple-inheritance, fundamental, pointer-to-member, and related type-info categories.

The chunk includes GNU extension and debug-mode helper exports: `__gnu_norm::_List_node_base`, `__gnu_debug::_Safe_iterator_base`, `_Safe_sequence_base`, `_Safe_local_iterator_base`, `_Safe_unordered_container_base`, `__gnu_parallel::_Settings`, `__gnu_cxx` atomic operations, pool allocation helpers, `stdio_sync_filebuf`, and multiple `stdio_filebuf` specializations.

Large standard-library groups visible here include stream buffer and iostream APIs, file streams, string streams, `ios_base` callbacks and storage helpers, locale facet construction/destruction/use functions, character conversion facets, messages and money facets, `std::future_error`, `std::random_device`, `std::condition_variable`, `std::filesystem` path/error/directory APIs, shared-pointer internals used by filesystem iterators, old ABI `std::basic_string` and `std::basic_string<wchar_t>` exports, and new ABI `std::__cxx11::basic_string<char>` and `std::__cxx11::basic_string<wchar_t>` exports.

The line-range endpoint lands inside the new-ABI wide-string block. Lines 3300-3513 are `std::__cxx11::basic_string<wchar_t, std::char_traits<wchar_t>, std::allocator<wchar_t> >` member and helper functions, ending at a `replace` overload. The rest of that overload family continues after this chunk.

## Control Flow And Consumers

This file has no internal control flow. Its operational role comes from the libstdc++ ABI test flow. Configure exports `baseline_dir` as `config/abi/post/${abi_baseline_pair}` and passes the ABI-specific baseline location to the testsuite. The testsuite `baseline_symbols` target checks that `${baseline_dir}/${baseline_subdir}/baseline_symbols.txt` exists, and `new-abi-baseline` can regenerate it by running `scripts/extract_symvers` against `../src/.libs/libstdc++.so`.

During `make check-abi`, `testsuite/libstdc++-abi/abi.exp` selects the baseline file, extracts current symbols from the built `libstdc++.so` into `current_symbols.txt`, builds `testsuite_abi_check.cc`, downloads both symbol lists, and runs `abi_check --check-verbose current_symbols.txt baseline_symbols.txt`. This chunk contributes the expected IA-64 exported function set used by that comparison.

## State And Invariants

The important state encoded here is the stable public ABI of libstdc++ for `ia64-linux-gnu`. Each line is an expected exported function plus version binding. Ordering appears grouped mostly by mangled name/category rather than by source file, and the baseline checker depends on exact symbol presence, spelling, symbol kind, and version annotation.

The range preserves dual ABI state for strings: older `std::basic_string` manglings such as `_ZNSs...` and newer `std::__cxx11::basic_string...` manglings both appear. It also preserves compatibility aliases where an older non-default version is still exported beside a newer default version, for example several string internals, stream `is_open` and `ignore` overloads, `char_traits::eq`, `condition_variable::wait`, and `istreambuf_iterator::operator++`.

## Dependencies

The file depends structurally on the output format produced by `sources/gcc/libstdc++-v3/scripts/extract_symvers` and semantically on ELF symbol versioning. Symbol names are Itanium C++ ABI manglings, so interpretation depends on the C++ ABI demangler and libstdc++ naming conventions. The baseline path is selected by libstdc++ configure logic through `abi_baseline_pair` and optional multilib `baseline_subdir_switch`.

The exported APIs represented here depend on many libstdc++ implementation areas: libsupc++ C++ ABI runtime, exception classes, debug containers, parallel mode settings, GNU extension file buffers and allocators, iostreams, locale and facets, threading primitives, filesystem, random-device support, and both old and new string ABIs.

## Risks

Because this is an ABI contract file, accidental edits are high risk even though the file is plain text. Removing a line can make an intentionally preserved export look like an ABI regression. Adding a line with the wrong version can bless an unintended export. Changing `@` to `@@` or the reverse can alter default-version semantics. Re-sorting without preserving exact content can also obscure meaningful compatibility aliases.

The chunk is architecture-specific. IA-64 may expose or omit symbols differently from other libstdc++ baselines, so cross-architecture normalization would be unsafe unless driven by generated symbol evidence. The file is also generated-like but committed; manual edits should be validated with `make check-abi` or by regenerating with `new-abi-baseline` for the same target.

## Unresolved Cross-Chunk References

The file continues through line 6154, so this chunk only covers the first part of the baseline. The new-ABI wide-string overload group that starts before line 3513 continues into the next chunk, and later chunks are expected to contain additional `FUNC`, `OBJECT`, and possibly `TLS` records not visible here.

Whole-file conclusions about total symbol counts, all object exports, all TLS exports, and whether every overload family is complete require later chunks. The per-file merged report should reconcile this chunk with following ranges before describing the full IA-64 libstdc++ ABI baseline.
