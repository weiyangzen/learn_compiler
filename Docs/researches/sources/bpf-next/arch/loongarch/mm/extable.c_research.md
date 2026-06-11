# Research: sources/bpf-next/arch/loongarch/mm/extable.c

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/mm/extable.c`
- Purpose: LoongArch exception-table dispatcher and fixup handlers.
- Important symbols: `get_ex_fixup()`, `regs_set_gpr()`, `ex_handler_fixup()`, `ex_handler_uaccess_err_zero()`, and `fixup_exception()`.
- Dependencies/integration: interprets `struct exception_table_entry` types emitted by asm/C code; delegates BPF-specific fixups to `ex_handler_bpf()`.
- Risks: register writes use byte offsets into `pt_regs`, so `EX_DATA_REG_*` encoding must stay synchronized with asm macros; unknown exception types hit `BUG()`.
- Study notes: this is the glue that makes `copy_user`, `clear_user`, probe-memory BPF loads, and similar fault-tolerant accesses work.
