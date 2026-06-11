# Research: sources/binutils-gdb/gas/config/obj-coff-seh.c

Source group: `group-000173-8cda1cea4886`
Grouped report: `Docs/researches/groups/group-000173-8cda1cea4886_research.md`

## `sources/binutils-gdb/gas/config/obj-coff-seh.c`
- Purpose: parses `.seh_*` directives and emits COFF `.pdata`/`.xdata` unwind metadata for x64, ARM, MIPS-family targets.
- Important symbols/configuration: target classifier `seh_get_target_kind`; directive handlers like `obj_coff_seh_proc`, `obj_coff_seh_endproc`, `obj_coff_seh_handler`, `obj_coff_seh_endprologue`, x64 builders `seh_x64_make_prologue_element`, `seh_x64_read_reg`, `obj_coff_seh_pushreg/save/stackalloc/setframe/pushframe`; emitters `seh_x64_write_function_xdata`, `seh_arm_write_function_pdata`, `write_function_pdata`.
- Dependencies: depends on shared SEH globals/helpers from the included shared file and on many GAS emit/expression primitives (`emit_expr`, `symbol_temp_new_now`, `frag_align`, `md_number_to_chars`).
- Integration role: converts assembler pseudo-ops into backend-neutral `seh_context` state and finally serialized unwind tables in COFF sections.
- Risks/study notes: target gating is strict but asymmetric: some directives warn-and-ignore, others hard-error on malformed state. x64 encoding logic has compact range/alignment rules that mirror PE unwind ABI; off-by-one or scale mistakes here would corrupt unwind info silently. Context lifetime is manual and finalized both on `.seh_endproc` and EOF error path.
