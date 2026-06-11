# Research: sources/binutils-gdb/gas/config/obj-coff.h

Source group: `group-000173-8cda1cea4886`
Grouped report: `Docs/researches/groups/group-000173-8cda1cea4886_research.md`

## `sources/binutils-gdb/gas/config/obj-coff.h`
- Purpose: COFF backend configuration header exposing macros, aux-entry accessors, symbol-flag bits, and hook bindings used by generic GAS code.
- Important symbols/configuration: `OBJ_COFF`, target-format selection blocks, `OBJ_COFF_MAX_AUXENTRIES`, `SYM_AUXENT/SYM_AUXINFO`, many `SA_GET_/SA_SET_` macros for COFF aux fields, `SF_*` internal symbol flags, hook macros like `obj_frob_symbol`, `obj_frob_section`, `FINALIZE_SECTION_RELOCS`.
- Dependencies: includes `coff/internal.h`, target-specific COFF headers, `bfd/libcoff.h`; expects GAS symbol/object storage model.
- Integration role: compile-time adaptation layer between generic assembler flows and COFF’s richer native symbol/aux schema.
- Risks/study notes: many invariants are encoded as macros rather than functions, so misuse is hard to debug. `OBJ_COPY_SYMBOL_ATTRIBUTES` has TE/I386AIX-specific semantics for forwarded segments. The header also exposes SEH finalization hook wiring via `obj_coff_generate_pdata`.
