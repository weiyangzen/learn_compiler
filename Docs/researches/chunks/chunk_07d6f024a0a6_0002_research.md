# Chunk Research: chunk_07d6f024a0a6_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/i386-solaris/amd64/baseline_symbols.txt`  
Line range: 3508-6112

## Scope

This chunk is the final 2,605-line slice of the i386-Solaris amd64 libstdc++ ABI baseline symbol list. It starts in the middle of the exported `std::__cxx11::basic_string<wchar_t, std::char_traits<wchar_t>, std::allocator<wchar_t> >` function family and continues through the end of the file. The records are not executable code; they are ABI data used by libstdc++'s ABI-checking machinery to verify that a built shared library exports exactly the expected symbols, object sizes, symbol kinds, and version nodes for this target.

The visible record forms are:

- `FUNC:<mangled-name>@@<version>` for exported functions.
- `OBJECT:<size>:<mangled-name>@@<version>` for exported data objects, vtables, RTTI records, typeinfo names, version-node marker objects, constants, and facet ids.
- `TLS:<size>:<mangled-name>@@<version>` for exported thread-local storage symbols.

Within this chunk there are 1,093 `FUNC` records, 1,510 `OBJECT` records, and 2 `TLS` records. The requested range ends at physical line 6112, which is also the end of `baseline_symbols.txt`.

## APIs and ABI Surface

The first large group records exported C++11 ABI string and string-stream APIs under `std::__cxx11`, mostly at `GLIBCXX_3.4.21` with later additions at `GLIBCXX_3.4.23`, `GLIBCXX_3.4.26`, `GLIBCXX_3.4.29`, and `GLIBCXX_3.4.35`. It includes wide-string constructors, assignment, concatenation, element access, and string-view/default-construction related overloads. It also includes `basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream` exports for both `char` and `wchar_t`, including move constructors, allocator-aware constructors, `str()` overloads, `swap`, seek, buffer update, overflow/underflow, and destructor variants.

The chunk exports locale facet APIs in both the old ABI namespace `std` and the C++11 ABI namespace `std::__cxx11`. Visible families include `collate`, `collate_byname`, `messages`, `messages_byname`, `numpunct`, `numpunct_byname`, `moneypunct`, `moneypunct_byname`, `time_get`, `time_get_byname`, `money_get`, `money_put`, `num_get`, `num_put`, and `codecvt`. The entries cover constructors, destructors, initialization helpers such as `_M_initialize_numpunct`, virtual methods, vtables, RTTI objects, typeinfo names, facet `id` objects, and guard variables for facet ids.

The function list also includes lower-level libstdc++ support APIs:

- `std::ios_base` lifecycle, callback, word-storage, move/swap, and `failure` exception constructors/destructors.
- Old `strstream`, `istrstream`, and `ostrstream` compatibility APIs and vtables.
- Allocation and deallocation operator exports, including sized and aligned forms across `GLIBCXX_3.4`, `GLIBCXX_3.4.14`, `GLIBCXX_3.4.17`, and `CXXABI_1.3.11`.
- Atomic flag and wait/notify internals such as `__atomic_flag_wait_explicit`, `__atomic_flag_for_address`, `std::__detail::__wait_impl`, `std::__detail::__notify_impl`, and `std::__detail::__wait_until_impl`.
- C++ formatting support under `std::__format`, including locale encoding conversion and `__do_vformat_to` instantiations for `char` and `wchar_t`.
- `to_chars`/`from_chars` helpers for float16 and bfloat16 values.
- PMR, filesystem, future, thread, error category, exception, bad-cast, bad-alloc, and type-info ABI support objects.

The CXXABI portion records the target's C++ runtime ABI exports: exception handling entry points, guard variable APIs, vector new/delete helpers, dynamic cast and demangling APIs, pointer and class type-info vtables, fundamental type RTTI names, transaction-memory cleanup, and newer exception support such as primary-exception initialization. This chunk also carries the target-specific `CXXABI_FLOAT128` surface for `__float128` typeinfo and pointer typeinfo.

## Control Flow

There is no procedural control flow in this file slice. The effective "flow" is declarative: each line contributes one expected dynamic symbol to the platform baseline. ABI validation tools consume the file as an ordered symbol inventory and compare it against generated symbol dumps from a built libstdc++/libsupc++ library.

The line ordering is still meaningful operationally. Related overloads and ABI families are grouped together, and C++ symbol aliases appear as repeated constructor/destructor forms (`C1`/`C2`, `D0`/`D1`/`D2`) or thunk entries. Later in the chunk, the record stream transitions from functions to many object records sorted primarily by object size, then ends with the two TLS records:

- `TLS:8:_ZSt11__once_call@@GLIBCXX_3.4.11`
- `TLS:8:_ZSt15__once_callable@@GLIBCXX_3.4.11`

ABI check control flow outside this file likely treats `FUNC`, `OBJECT`, and `TLS` differently when comparing symbol type and size. A function symbol may only need name and version matching, while object and TLS records also encode the expected byte size for this amd64 Solaris baseline.

## State and Data

The state represented here is the expected public ABI state for libstdc++ on `i386-solaris/amd64`. It captures symbol names after C++ ABI mangling, ELF/Solaris symbol version nodes, exported object sizes, and TLS object sizes. The dominant version nodes in this chunk are `GLIBCXX_3.4`, `GLIBCXX_3.4.21`, `GLIBCXX_3.4.29`, `GLIBCXX_3.4.31`, `GLIBCXX_3.4.35`, and `CXXABI_1.3`, with older and intermediate GLIBCXX/CXXABI versions preserved for backwards compatibility.

Important data-object families include:

- RTTI objects, typeinfo names, VTTs, and vtables for standard streams, locales, facets, exceptions, `std::thread`, `std::filesystem`, `std::pmr`, `std::__future_base`, and `__cxxabiv1` runtime type categories.
- `std::numeric_limits` static constants for built-in integer, floating, character, and extended integer types, including `char8_t`, `char16_t`, `char32_t`, `__int128`, and `unsigned __int128`.
- `std::ios_base` format flags, open modes, seek directions, stream state bits, callback/index state, and initializer objects.
- Locale category masks (`std::locale::collate`, `ctype`, `monetary`, `numeric`, `time`, `messages`, `all`, `none`) and facet `id` objects and guard variables.
- String static constants such as old-ABI and C++11-ABI `basic_string::npos` and old `_Rep::_S_max_size` entries.
- Version marker objects with size `0`, such as `GLIBCXX_3.4.31`, `GLIBCXX_3.4.34`, `GLIBCXX_3.4.35`, and `CXXABI_FLOAT128`.

Because this is an amd64 target baseline, object sizes such as 8-byte facet ids/TLS pointers, 56/72/80/88-byte vtables or RTTI-bearing layouts, and the 2,440-byte `ctype` tables are part of the ABI contract. Any size change is observable to the ABI checker even if the symbol name and version remain stable.

## Dependencies

This chunk depends on the libstdc++ ABI baseline generation and checking pipeline rather than on in-file code. The file path places it under `libstdc++-v3/config/abi/post/i386-solaris/amd64`, so it is selected for post-processing ABI expectations for the Solaris amd64 configuration. The baseline assumes the target's C++ ABI mangling, linker versioning, ELF/Solaris object model, and libstdc++ symbol-version map all agree with the names and versions recorded here.

The exported names depend on implementations and explicit template instantiations across libstdc++ and libsupc++, including:

- `std::__cxx11` dual-ABI string, stream, locale, and facet implementations.
- Classic `std` locale, stream, string, and strstream implementations retained for old ABI compatibility.
- libsupc++ runtime support for exceptions, RTTI, typeinfo vtables, vector construction/destruction, guard variables, demangling, and allocation APIs.
- C++20/C++23 library components that add wait/notify, format, syncbuf, float16/bfloat16 conversion, and `char8_t`/UTF codecvt ABI entries.
- Platform and compiler support for TLS, `__mbstate_t`, `__float128`, `__int128`, sized deallocation, aligned allocation, and symbol version nodes such as `GLIBCXX_3.4.35` and `CXXABI_FLOAT128`.

Many symbols are C++ ABI duplicates or variants rather than independent source-level APIs. Constructors/destructors appear as base/complete/deleting forms, virtual and non-virtual thunks record ABI entry points produced by inheritance layout, and vtable/typeinfo symbols record object layout and RTTI dependencies that are controlled by the compiler ABI.

## Risks and Edge Cases

- The chunk begins mid-family. Lines immediately before 3508 contain earlier `std::__cxx11::basic_string<wchar_t>` member exports, so interpreting the first visible string constructor group requires the previous chunk.
- Any addition, removal, rename, version-node change, or size change in these records can signal an ABI break or require an intentional baseline update. This is especially sensitive for `OBJECT` and `TLS` entries where the encoded size is part of the check.
- Dual ABI symbols are high risk: old `std::basic_string`/locale entries and new `std::__cxx11` entries coexist. Accidentally moving a symbol between namespaces or version nodes would break consumers built against either ABI.
- The newest visible version nodes (`GLIBCXX_3.4.34`, `GLIBCXX_3.4.35`, `CXXABI_FLOAT128`) imply recent ABI additions. Backporting or target-variant builds must preserve their conditional availability exactly.
- RTTI, vtable, and thunk entries are compiler-layout sensitive. Changes in class hierarchy, virtual functions, exception specifications, visibility, or target ABI settings can alter these records without direct edits to this file.
- `std::numeric_limits` and locale/static constants encode many tiny data objects. They are easy to overlook during manual review but are part of the exported data ABI.
- TLS records for `std::__once_call` and `std::__once_callable` depend on the target TLS model and thread runtime. A platform configuration that changes TLS emission could fail this baseline even if the source API appears unchanged.
- `__float128` and float16/bfloat16 symbols are target capability dependent. The Solaris amd64 baseline expects those exported ABI hooks; disabling or changing floating extension support would affect the symbol set.
- The version marker `OBJECT:0` records are not ordinary data payloads. Treating zero-sized version-node markers as removable dead entries would corrupt the symbol-version contract.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the full `std::__cxx11::basic_string<wchar_t>` export family because this range starts after several member functions such as `replace`, `reserve`, `_M_create`, `_M_mutate`, and `push_back`.
- The symbol-version map files and ABI test scripts that generate and validate `baseline_symbols.txt` are outside this chunk; they define how `FUNC`, `OBJECT`, and `TLS` records are parsed and compared.
- The source implementations for these exports are spread across libstdc++ string, stream, locale, formatting, synchronization, filesystem, PMR, exception, and libsupc++ runtime files. This chunk lists their ABI presence but not their implementation behavior.
- Earlier or sibling target baselines are needed to determine whether a symbol is specific to Solaris amd64, shared across Solaris variants, or generally present on all libstdc++ targets.
- The line range ends at the file end, so there is no following chunk for continuation. Any merged per-file report should treat this chunk as the terminal ABI inventory section.
