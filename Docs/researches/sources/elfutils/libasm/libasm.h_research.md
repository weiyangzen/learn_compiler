# Research: sources/elfutils/libasm/libasm.h

Source group: `group-004708-830f1d6bb1f6`
Grouped report: `Docs/researches/groups/group-004708-830f1d6bb1f6_research.md`

## `sources/elfutils/libasm/libasm.h`
Purpose: public API header for the assembler/disassembler library. Important symbols: opaque types (`AsmCtx_t`, `AsmScn_t`, `AsmScnGrp_t`, `AsmSym_t`, `DisasmCtx_t`), all exported `asm_*` and `disasm_*` functions, callback typedefs. Dependencies: `<gelf.h>`, `<stdint.h>`, `<stdbool.h>`. Integration role: installed consumer-facing contract for object construction and disassembly. Risks/study notes: API docs sometimes imply lookup/reuse behavior not matched by visible implementation (`asm_newscn`); threading guarantees are not documented here even though internal locks exist.
