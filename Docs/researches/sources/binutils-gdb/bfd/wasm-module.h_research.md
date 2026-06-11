# Research: sources/binutils-gdb/bfd/wasm-module.h

Source group: `group-000151-d8e97d1026cd`
Grouped report: `Docs/researches/groups/group-000151-d8e97d1026cd_research.md`

## `sources/binutils-gdb/bfd/wasm-module.h`
- Purpose: shared constants/macros for the wasm backend’s binary header, section naming scheme, and known custom-section/subsection identifiers.
- Important symbols/configuration: `WASM_MAGIC` and `WASM_VERSION` define the exact 8-byte file header. `WASM_SECTION_PREFIX` and `WASM_SECTION(number, name)` normalize BFD section names to `.wasm.*`. Named constants cover `name`, `reloc.*`, `linking`, `dylink`, and the function/local subsection IDs.
- ABI/layout relevance: `WASM_VERSION` is explicitly documented as a fixed 32-bit little-endian integer, not LEB128, which directly drives `wasm_read_version`/header writing behavior.
- Dependencies: none beyond basic preprocessor use; intended to be included by `wasm-module.c`.
- Integration role: canonical naming and encoding contract for the wasm backend, ensuring scan and write paths use the same section identity rules.
- Risks: the `WASM_SECTION(number, name)` macro ignores `number` except as documentation/error-checking intent, so section-ID/name consistency is enforced by callers rather than the macro itself.
- Study notes: this header is small but central; understanding the `.wasm.*` naming convention is necessary to follow how `wasm-module.c` maps between wasm section IDs and BFD sections.
