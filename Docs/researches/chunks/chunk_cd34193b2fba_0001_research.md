# Chunk Research: chunk_cd34193b2fba_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/sparc-solaris/sparcv9/baseline_symbols.txt`
Line range: 1-3507

## Chunk Role

This chunk is the first 3507 lines of a 6099-line libstdc++ ABI baseline for the SPARC V9 Solaris target. It is not executable source code; it is a machine-readable symbol contract used by libstdc++ ABI checks to compare the exported symbols of a built shared library against the expected target baseline.

Every line in this chunk has the same shape:

`FUNC:<mangled-symbol>@@<version-node>`

All 3507 entries in this range are `FUNC` entries. No `OBJECT`, `TLS`, `COMMON`, or other symbol kinds are visible in this chunk.

## APIs And ABI Surface

The visible API surface is exported function symbols from libstdc++ and libsupc++/C++ ABI support. The entries are stored as mangled names plus ELF symbol version nodes, so the source-of-truth API identity is the raw symbol string, not the demangled display name.

Major exported families visible in this chunk:

- C++20 module initializers for `std` and `std.compat`, versioned `GLIBCXX_3.4.35`, at lines 1-2.
- Transactional-memory clone symbols for standard exception types, including `std::exception`, `std::bad_exception`, `std::logic_error`, `std::runtime_error`, `std::range_error`, `std::domain_error`, `std::length_error`, `std::out_of_range`, `std::overflow_error`, `std::underflow_error`, and `std::invalid_argument`, mostly versioned `GLIBCXX_3.4.22` or `CXXABI_1.3.10`, at lines 3-71.
- `__cxxabiv1` RTTI and exception-matching internals, including type-info destructors and virtual operations such as `__do_catch`, `__do_upcast`, `__do_dyncast`, pointer/function classification, and pointer catch helpers, starting at line 72.
- `__gnu_debug` safe iterator, safe sequence, safe unordered container, and debug error formatter support, starting at line 102.
- `__gnu_parallel::_Settings` getters/setters at lines 121-122.
- `__gnu_cxx` support routines, including atomic add/exchange, pool allocator support, `stdio_sync_filebuf` overloads for `char` and `wchar_t`, verbose terminate handling, and pool/free-list internals, starting at line 123.
- Large blocks of old-ABI `std::basic_string<char>` and `std::basic_string<wchar_t>` members, plus stringbuf/istringstream/ostringstream exports.
- Locale and facet-related exports, including `std::locale`, ctype, collate, codecvt, num_get/num_put, time_get, money_get, and money_put families.
- Newer library feature surfaces such as `std::pmr` memory resources, pool resources, `std::chrono` time-zone database functions/clocks, `std::condition_variable_any`, `std::bad_array_new_length`, and UTF codecvt base classes.
- New C++11 ABI namespace symbols under `std::__cxx11`, especially string streams and `std::__cxx11::basic_string<char>`/`basic_string<wchar_t>` APIs.

Version-node distribution in this chunk is broad. The most common visible nodes are `GLIBCXX_3.4` with 1579 entries, `GLIBCXX_3.4.21` with 947 entries, `GLIBCXX_3.4.26` with 369 entries, and `GLIBCXX_3.4.22` with 69 entries. The chunk also contains C++ ABI nodes from `CXXABI_1.3` through newer increments such as `CXXABI_1.3.17`, plus recent libstdc++ nodes through `GLIBCXX_3.4.35`.

## Control Flow

There is no runtime control flow in this file. Its effective control flow is external and data-driven:

1. libstdc++ build or ABI tooling enumerates exported dynamic symbols for the target library.
2. Tooling normalizes each symbol into kind, mangled name, and version node.
3. The generated symbol set is compared against this baseline.
4. Missing, added, re-versioned, or reclassified symbols become ABI changes or test failures, depending on the surrounding ABI-check policy.

Within the chunk, ordering appears lexical by mangled symbol name. That ordering is significant for stable diffs and deterministic comparison artifacts, even though it does not express execution order.

## State

The state represented here is the expected exported ABI state for `libstdc++-v3/config/abi/post/sparc-solaris/sparcv9`. Each line is an independent ABI assertion:

- symbol kind: always `FUNC` in this chunk
- symbol identity: the exact Itanium C++ ABI mangled name after `FUNC:`
- symbol version: the exact node after `@@`, such as `GLIBCXX_3.4.21` or `CXXABI_1.3`

This chunk preserves several ABI eras at once: original `GLIBCXX_3.4` exports, the C++11 ABI namespace introduced under `std::__cxx11` and heavily versioned around `GLIBCXX_3.4.21`, and later additions through `GLIBCXX_3.4.35`. The coexistence of old `std::basic_string` symbols and `std::__cxx11::basic_string` symbols is intentional ABI compatibility state.

## Dependencies

The baseline depends on multiple external contracts:

- GCC/libstdc++ ABI extraction and comparison scripts that understand `baseline_symbols.txt` format.
- Solaris/SPARC V9 linker and dynamic symbol versioning behavior.
- Itanium C++ ABI mangling conventions for C++ functions, constructors, destructors, thunks, transaction clones, and abi-tagged names.
- libstdc++ symbol version maps defining `GLIBCXX_*` nodes.
- libsupc++/C++ ABI support defining `CXXABI_*` nodes.
- Platform C/C++ runtime types visible in mangled signatures, such as `__FILE`, `__mbstate_t`, `tm`, locale handles, and Solaris-sized integer types.

Consumers should treat raw mangled names as authoritative. Demangling is useful for review, but the baseline comparison depends on exact bytes in this file.

## Risks

- Any accidental edit to a line can silently change the expected ABI for SPARC Solaris, causing false ABI failures or masking real ABI regressions.
- Symbol version suffixes are as important as names. A symbol kept under the wrong `GLIBCXX_*` or `CXXABI_*` node changes the binary compatibility contract.
- Constructor/destructor variants (`C1`, `C2`, `D0`, `D1`, `D2`) look duplicative after demangling but are distinct ABI entries and must not be deduplicated.
- Old and new string ABI symbols coexist. Removing either family would affect compatibility with code built against different libstdc++ ABI modes.
- This is platform-specific. Regenerating from a non-SPARC, non-Solaris, or non-sparcv9 build would likely produce an invalid baseline.
- The chunk contains recent `GLIBCXX_3.4.35` symbols alongside much older nodes, so tooling that assumes monotonic version grouping by line order would be wrong.
- The chunk boundary splits a contiguous `std::__cxx11::basic_string<wchar_t>` constructor/export block. Any per-file synthesis must join the next chunk before drawing conclusions about that API family's full export coverage.

## Unresolved Cross-Chunk References

- Lines 3500-3507 end inside the `std::__cxx11::basic_string<wchar_t, std::char_traits<wchar_t>, std::allocator<wchar_t> >` constructor group. The next chunk begins with additional constructors, destructors, assignment operators, and likely related overloads, so this chunk alone cannot summarize the full `wchar_t` C++11 string export set.
- Non-`FUNC` symbol kinds, if any, are not visible in this range and must be checked in later chunks.
- Whole-file totals and final ABI family coverage require merging all chunks because this range is only 3507 of 6099 lines.
- The role of any later `OBJECT` data symbols, vtables, typeinfo objects, or allocator/static state cannot be inferred from this chunk.
