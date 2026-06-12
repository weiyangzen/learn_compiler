# Chunk Research: chunk_6160e3dbdf77_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/m68k-linux-gnu/baseline_symbols.txt`
Line range: 1-3513

## Chunk Purpose

This chunk is the first 3,513 lines of the m68k GNU/Linux libstdc++ ABI baseline symbol list. It is not executable C++ source; it is a data contract consumed by libstdc++ ABI comparison tooling to decide whether a built `libstdc++.so` for the `m68k-linux-gnu` target still exports the expected symbols at the expected symbol versions.

Every line in this range has the form:

```text
FUNC:<mangled-or-assembler-symbol><version-binding><symbol-version>
```

The chunk contains only function exports: 3,513 `FUNC` entries, with no `OBJECT`, `TLS`, or unversioned records visible in this range. Most entries use the default-version binding `@@`; 27 entries use a non-default compatibility binding `@`, preserving older exported implementations while newer default symbols coexist.

## APIs And ABI Surface

The visible API surface is broad and includes both public standard-library ABI and implementation/runtime support ABI:

- C++20 module initializer symbols for `std` and `std.compat` at `GLIBCXX_3.4.35`.
- Transactional-memory clone symbols for exception constructors/destructors and `what()` methods.
- Core C++ ABI RTTI/typeinfo support under `__cxxabiv1`, including `__class_type_info`, `__si_class_type_info`, `__vmi_class_type_info`, `__pointer_type_info`, `__function_type_info`, and related destructors/catch/upcast/dyncast helpers.
- GNU extension support under `__gnu_cxx`, including atomic add/exchange helpers, pool allocator internals, `stdio_sync_filebuf`, `__verbose_terminate_handler`, and free-list/pool operations.
- Debug-mode container and iterator infrastructure under `__gnu_debug`, including safe iterator attach/detach, sequence swap/revalidation, unordered-container base operations, and new const-qualified compatibility additions at `GLIBCXX_3.4.35`.
- Legacy copy-on-write `std::basic_string` ABI symbols, especially `std::string`/`std::wstring` aliases, including old `GLIBCXX_3.4` exports and later additions such as `starts_with`, `ends_with`, `contains`, `data`, `front/back`, move/initializer-list overloads, and no-argument `reserve`.
- C++11 ABI string symbols under `std::__cxx11::basic_string` for `char` and `wchar_t`, including constructors, assignment, append/insert/replace/erase/reserve, `string_view` conversions, `starts_with`/`ends_with`/`contains`, and internal `_M_*`/`_S_*` helpers.
- I/O stream and stream buffer APIs for `char` and `wchar_t`, including `basic_ifstream`, `basic_ofstream`, string streams, `stdio_sync_filebuf`, and file open/close/is_open/swap/move entry points.
- Locale facets and formatting/parsing APIs, including `collate`, `messages`, `numpunct`, `time_get`, `money_get`, `codecvt_byname`, and related by-name facet constructors/destructors.
- C++17 filesystem exports under `std::filesystem`, including `path`, `directory_entry`, `directory_iterator`, `recursive_directory_iterator`, status/equivalent/copy/remove/current_path/temp_directory_path/permissions/resize_file/read_symlink/create_symlink/hard_link_count, plus dual path ABI variants where visible.
- Miscellaneous standard-library support including `std::chrono`, `std::random_device`, `std::error_category`, `std::logic_error`/`runtime_error` families, list node base helpers, shared-pointer locking helpers, and numeric formatting support.

The version coverage visible in the chunk spans `CXXABI_1.3` through `CXXABI_1.3.17` and `GLIBCXX_3.4` through `GLIBCXX_3.4.35`. The highest-volume visible versions are `GLIBCXX_3.4`, `GLIBCXX_3.4.21`, and `GLIBCXX_3.4.26`, corresponding to the original baseline ABI, the C++11 ABI transition, and C++17 filesystem/string-view era additions.

## Control Flow

There is no runtime control flow in this file. The effective control flow is external:

1. Build or ABI-test tooling enumerates exported dynamic symbols from a target libstdc++ build.
2. The tooling compares symbol kind, mangled name, default/non-default version binding, and symbol-version node against this baseline.
3. Missing symbols, changed version nodes, changed default bindings, or unexpected removals are treated as ABI compatibility failures for this target.

The ordering in this chunk is therefore significant as a stable baseline artifact, even though the individual lines are declarative records rather than instructions.

## State And Data Model

The only state represented here is the expected exported ABI set for `m68k-linux-gnu`.

- Symbol kind: all visible entries are `FUNC`.
- Symbol identity: Itanium C++ ABI mangled names plus a few special assembler-level names, such as module initializer symbols.
- Version binding: `@@` marks the default symbol version; `@` marks an older/non-default compatibility export.
- Version namespace: entries belong to either `GLIBCXX_*` or `CXXABI_*` version nodes.
- Target-specific ABI details: sizes and parameter encodings reflect the m68k target ABI. For example, many `basic_string` size/position parameters are encoded as `j` (`unsigned int`), so blindly comparing this list to a 64-bit target baseline would be wrong.

Because this is a baseline file, small textual edits can represent major ABI changes. A single mangled-name typo, version-node change, or `@`/`@@` binding change can make the ABI checker accept an incompatible library or reject a compatible one.

## Dependencies

This chunk depends on several external contracts:

- GCC/libstdc++ ABI-checking infrastructure under `libstdc++-v3/config/abi`, which interprets `baseline_symbols.txt` records.
- GNU symbol versioning semantics from the linker/dynamic loader, especially the distinction between `@` and `@@`.
- Itanium C++ ABI mangling for C++ names, constructors/destructors, RTTI support, namespaces, template instantiations, and ABI tags such as `B5cxx11`.
- The libstdc++ version script and actual compiled library objects that must produce these exact exports.
- Target ABI conventions for `m68k-linux-gnu`, which affect mangled parameter encodings and the expected symbol set.
- C++ ABI runtime version nodes (`CXXABI_*`) and libstdc++ version nodes (`GLIBCXX_*`) that must remain consistent with other per-target baseline files.

## Risks

- ABI regression risk is high if any listed symbol is removed, renamed, assigned a different version node, or changed from default to non-default version binding.
- The file is large and mechanically generated/curated, so manual edits are error-prone. Duplicated-looking entries are often intentional constructor/destructor variants or default/non-default version aliases.
- Legacy `std::basic_string` and `std::__cxx11::basic_string` symbols coexist in this range. Removing either family would break consumers built against different libstdc++ ABIs.
- The visible `GLIBCXX_3.4.35` additions show that this baseline includes recent ABI surface; older build trees or incomplete backports may fail against it.
- The chunk contains many internal-looking `_M_*` and `_S_*` symbols that are still exported ABI. Treating them as private implementation details during cleanup would be unsafe.
- Cross-target copy/paste is risky because m68k mangling uses target-size-dependent encodings.

## Unresolved Cross-Chunk References

- The source file continues through line 6079. This chunk cannot establish the complete per-file ABI surface by itself.
- Lines 3513-3514 split the `std::__cxx11::basic_string<wchar_t>` `replace` overload family. Line 3513 ends with a `replace(iterator, iterator, wchar_t const*, wchar_t const*)`-style symbol, and line 3514 continues with another `replace` overload. The next chunk must be merged without treating line 3513 as the end of the logical `wstring` section.
- Later chunks are expected to contain the rest of the `std::__cxx11::basic_string<wchar_t>` constructors/destructors/operators and any remaining libstdc++ exports, including possible object/typeinfo/vtable records not visible in this chunk.
- Whole-file conclusions about total symbol counts, complete version-node distribution, and whether all symbol kinds are represented require the remaining chunks.
