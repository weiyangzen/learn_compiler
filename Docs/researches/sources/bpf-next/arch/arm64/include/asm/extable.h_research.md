# Research: sources/bpf-next/arch/arm64/include/asm/extable.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/extable.h`
Purpose: arm64 exception-table entry format and fixup hooks. Key symbols: `struct exception_table_entry` with relative offsets plus `type/data`, `ARCH_HAS_RELATIVE_EXTABLE`, `swap_ex_entry_fixup`, `fixup_exception()`, optional `ex_handler_bpf()`. Depends on `pt_regs` and BPF JIT config; integrates with fault-tolerant uaccess and BPF exception recovery. Risks/study: arm64 extables carry extra `type/data`, not just insn/fixup pairs.
