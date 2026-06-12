# Chunk Research: chunk_f9d27796d467_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/x86_64-linux-gnu/baseline_symbols.txt`
Line range: 3514-6160

## Scope

This chunk is the final 2,647-line slice of the x86_64 GNU/Linux libstdc++ ABI baseline symbol list. It is data, not executable C++ source. Each row records one exported ABI surface entry in the form `FUNC:<mangled-symbol>@@<version>` or `OBJECT:<size>:<mangled-symbol-or-version-node>@@<version>`.

Within this line range:

- `FUNC` entries: 1,133 rows, from line 3514 through line 4646.
- `OBJECT` entries: 1,514 rows, from line 4647 through line 6160.
- The file ends at line 6160, so this chunk has no following chunk dependency.
- Version tags include `GLIBCXX_3.4` through `GLIBCXX_3.4.35`, many `CXXABI_1.3*` tags, `CXXABI_FLOAT128`, and `CXXABI_TM_1`.

## APIs And ABI Surfaces

The first visible group continues the C++11 ABI namespace `std::__cxx11::basic_string<wchar_t>` surface. It covers wide-string mutating and construction APIs such as `replace`, `reserve`, `_M_erase`, `_M_append`, `_M_assign`, `_M_create`, `_M_mutate`, `_S_assign`, `push_back`, constructors, destructors, assignment operators, `operator[]`, and `operator+=`. Most of these rows are tagged `GLIBCXX_3.4.21`, with newer additions such as no-argument `reserve()` under `GLIBCXX_3.4.29` and constrained default-constructor variants under `GLIBCXX_3.4.35`.

The next large API family is C++11 ABI locale and string stream support:

- `std::__cxx11::collate_byname`, `messages_byname`, `numpunct_byname`, `moneypunct_byname`, and `time_get_byname` for `char` and `wchar_t`.
- `std::__cxx11::basic_stringbuf`, `basic_istringstream`, `basic_ostringstream`, and `basic_stringstream` for both narrow and wide character instantiations.
- `basic_stringbuf` transfer helpers such as `__xfer_bufptrs`, `_M_update_egptr`, `_M_stringbuf_init`, `_M_sync`, `_M_pbump`, `seekoff`, `seekpos`, `overflow`, `pbackfail`, `showmanyc`, `underflow`, `str`, `swap`, move construction, allocator-aware construction, and move assignment.

The chunk also exports classic, pre-`std::__cxx11` iostream and locale symbols. Visible groups include `std::basic_ios`, `basic_istream`, `basic_ostream`, `basic_iostream`, file streams, string streams, deprecated `strstream` classes, locale facets such as `ctype`, `codecvt`, `collate`, `num_get`, `num_put`, `numpunct`, `messages`, `time_get`, `time_put`, `money_get`, `money_put`, and `moneypunct`, plus `std::has_facet` and `std::use_facet` instantiations.

Newer library surfaces visible in the chunk include:

- `std::to_chars` and `std::from_chars` floating-point overloads for `float`, `double`, `long double`, `_Float128`, float16 helper shims, and bfloat16 helper shims.
- `std::__format` formatting internals for narrow and wide formatting sinks and locale encoding conversion.
- `std::pmr::memory_resource` and `std::pmr::monotonic_buffer_resource` RTTI/vtables, with pool-resource typeinfo.
- `std::filesystem::filesystem_error` and `std::filesystem::__cxx11::filesystem_error` RTTI/vtables.
- `std::__future_base` state/result RTTI/vtables, `std::thread::_State`, `std::future_category`, and atomic flag helper functions.
- Global aligned/sized allocation and deallocation operators under both `GLIBCXX` and `CXXABI` version namespaces.

The C++ runtime ABI surface is present near the end of the function section. It includes `__cxa_allocate_exception`, catch/throw lifecycle functions, guard variable routines, vector construction/destruction helpers, `__dynamic_cast`, `__gxx_personality_v0`, pure/deleted virtual handlers, bad-array throw helpers, demangling, thread-local destructor registration, and transactional-memory cleanup.

The object section contains ABI version-node markers, exported data objects, RTTI objects, typeinfo names, VTTs, vtables, facet `id` objects, guard variables for facet IDs, numeric limits constants, `ios_base` constants, locale category constants, placeholders, `npos`, and other static exported state.

## Control Flow

There is no local control flow in this file chunk. The control behavior is implicit in how libstdc++ ABI validation tools consume the rows:

1. Build or install a target libstdc++ shared object.
2. Extract exported symbols and versions from that binary.
3. Compare the extracted symbol set against this baseline.
4. Treat removed, renamed, resized, or re-versioned baseline entries as ABI regressions unless explicitly accounted for by the ABI maintenance workflow.

Ordering still matters operationally because the baseline is maintained as a sorted, deterministic text artifact. This chunk transitions from function rows to object rows at line 4647. The first object records are zero-sized version-node entries such as `CXXABI_1.3`, followed by real exported object rows with sizes.

## State

The durable state represented by this chunk is the expected exported ABI for the configured target `x86_64-linux-gnu`. Important state dimensions are:

- Symbol kind: `FUNC` versus `OBJECT`.
- For objects, byte size recorded after `OBJECT:`.
- Mangled symbol spelling, including ABI namespace spelling such as `std::__cxx11`.
- Symbol version suffix, for example `GLIBCXX_3.4.21` or `CXXABI_1.3.11`.
- Static data contracts such as locale facet IDs, guard variables, `ios_base` flags, `locale` category constants, `numeric_limits` members, `basic_string::npos`, and vtable/typeinfo object sizes.

The object-size field is especially ABI-sensitive for RTTI, vtables, VTTs, and exported static data. Examples in this chunk include 8-byte facet IDs and guard variables, 40/56/72/80/88/96-byte vtables and RTTI-related objects, and zero-sized version-node markers.

## Dependencies

The visible symbols depend on the libstdc++ dual ABI layout. Both old `std::basic_string`/stream/facet symbols and C++11 ABI `std::__cxx11` symbols are present, so consumers and tests must preserve both families where the target promises backward compatibility.

The chunk also depends on the Itanium C++ ABI exported by libsupc++/libstdc++ on this platform. `__cxa_*`, `__gxx_personality_v0`, RTTI typeinfo names, vtables for `__cxxabiv1` classes, allocation operators, and exception helpers are part of that contract.

Locale and iostream entries depend on instantiated templates for both `char` and `wchar_t`, plus `istreambuf_iterator` and `ostreambuf_iterator` specializations. Their vtables, `id` objects, guard variables, and `use_facet`/`has_facet` functions must remain consistent with the actual facet class hierarchy.

Newer rows depend on feature-specific library code and compiler/runtime support:

- Floating `to_chars`/`from_chars` depends on the configured floating-point conversion implementation and `_Float128` support.
- `CXXABI_FLOAT128` entries encode target support for float128 ABI typeinfo.
- `std::format` internals depend on the library formatting implementation and locale conversion support.
- `std::pmr`, filesystem, future/thread, and atomics depend on their corresponding libstdc++ source components and platform threading/atomic configuration.

## Risks

Because this is a baseline file, the highest risk is accidental ABI drift. Removing a row, changing a mangled spelling, changing an object size, or moving a symbol to a different version tag can break compatibility for already-built binaries.

The line range starts in the middle of the `std::__cxx11::basic_string<wchar_t>` symbol family. Analysis of wide-string ABI completeness must include the preceding chunk because constructors, member functions, non-member operators, and static data for related string types are split across chunk boundaries.

The object rows are easy to underestimate because many are compiler-emitted support symbols rather than hand-written APIs. Vtables, VTTs, typeinfo, typeinfo names, facet IDs, and guard variables are still externally visible ABI and should not be pruned as "metadata" without checking ABI policy.

The dual ABI symbols are a compatibility hazard. A change that appears to update only C++11 `std::__cxx11` APIs can still require corresponding old-ABI rows, stream insertion/extraction overloads, typeinfo, or static data to remain stable.

Version-tag additions from newer standards are interleaved with older baseline entries. For example, `GLIBCXX_3.4.29`, `GLIBCXX_3.4.31`, `GLIBCXX_3.4.34`, and `GLIBCXX_3.4.35` rows coexist with `GLIBCXX_3.4` and `GLIBCXX_3.4.21`. Regenerating or sorting the file with a different toolchain could produce noisy changes if version-node handling differs.

The final object section contains target- and configuration-sensitive symbols such as `_Float128`, `char8_t` codecvt objects, filesystem errors, PMR resources, and format internals. These are likely to vary across target triples or GCC/libstdc++ versions and should be reviewed before copying this baseline to another configuration.

## Unresolved Cross-Chunk References

The preceding chunk is needed to understand the complete `std::__cxx11::basic_string<wchar_t>` API group because this chunk begins at `replace` overloads rather than at the start of the class's exported member set.

The preceding chunk likely also contains earlier function rows for `std::__cxx11::basic_string<char>`, locale facets, stream classes, exception classes, and other API groups whose object rows appear in this chunk. Many vtables and typeinfo objects here refer to classes whose constructors, destructors, or virtual members may be listed outside this chunk.

No following chunk exists, so unresolved references after line 6160 are not cross-chunk within this file. Any remaining resolution must come from earlier chunks or from the libstdc++ source files that define the exported symbols.
