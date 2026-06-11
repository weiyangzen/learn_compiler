# Research: sources/binutils-gdb/bfd/wasm-module.c

Source group: `group-000151-d8e97d1026cd`
Grouped report: `Docs/researches/groups/group-000151-d8e97d1026cd_research.md`

## `sources/binutils-gdb/bfd/wasm-module.c`
- Purpose: BFD backend for raw WebAssembly module files. It recognizes wasm magic/version, scans sections into BFD sections, optionally synthesizes symbols from the custom `name` section, and writes sections back out.
- Important symbols/configuration: `tdata_type` stores synthesized symbol state. `wasm_numbered_sections[]` maps standard section IDs to `.wasm.*` names from `wasm-module.h`. `wasm_vec` is the target descriptor wiring this implementation into BFD jump tables.
- Parsing primitives: `wasm_read_leb128` is a local stream reader for unsigned/signed LEB128 values; comments note it is deliberately permissive compared with strict wasm validation. `wasm_read_magic`, `wasm_read_version`, and `wasm_read_header` gate format recognition.
- Scan flow: `wasm_scan` reads the module sequentially, creates numbered sections or `.wasm.<custom-name>` sections, stores contents in memory, and assigns synthetic VMAs starting at `0x80000000`. `wasm_scan_name_function_section` parses the `name` custom section’s function subsection and emits `BSF_GLOBAL|BSF_FUNCTION` symbols into `.space.function_index`.
- Write flow: `wasm_compute_section_file_positions` writes the file header, emits numbered sections in canonical numeric order, then emits custom sections by section iteration order. `wasm_set_section_contents` lazily triggers that layout pass before writing section bytes. `wasm_write_object_contents` only writes the wasm header.
- Symbol APIs: `wasm_get_symtab_upper_bound`, `wasm_canonicalize_symtab`, `wasm_make_empty_symbol`, `wasm_print_symbol`, and `wasm_get_symbol_info` provide the minimum BFD symbol-table surface once names were harvested.
- Dependencies: BFD section/symbol/allocation APIs, `_bfd_safe_read_leb128`, `startswith` from libiberty, and constants/macros from `wasm-module.h`.
- Integration role: lightweight object-file adapter for tools that want section-oriented access to `.wasm` binaries without full semantic decoding of instructions/imports/relocations.
- Risks: the parser intentionally accepts some invalid LEB128 encodings; comments call this out. Section writing does not preserve original custom-section ordering relative to numbered sections, and arbitrary section names are treated as already containing valid raw headers. Symbol extraction only handles the function subsection of the `name` custom section.
- Study notes: split understanding into three layers: header/LEB helpers, `wasm_scan` section materialization, and `wasm_scan_name_function_section` symbol synthesis. The file is intentionally shallow: it models wasm as containers of opaque section payloads rather than decoding the full binary format.
