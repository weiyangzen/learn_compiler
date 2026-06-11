# Research: sources/bpf-next/arch/riscv/lib/uaccess.S

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/lib/uaccess.S`
- Purpose and integration: main usercopy and `clear_user` assembly routines, including vector-dispatch trampolines and scalar fault-tolerant copies with exception-table fixups.
- Key symbols/config/deps/risks: `fixup` wraps loads/stores with `_asm_extable`; scalar copy has aligned word-copy and shift-copy modes; `SR_SUM` is toggled around accesses. Study the return convention carefully: on fault these routines return uncopied byte count, not errno.
