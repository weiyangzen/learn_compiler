# Research: sources/bpf-next/arch/loongarch/include/asm/jump_label.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/jump_label.h`
Architecture static-key/jump-label implementation. It defines jump-table entry assembly with relative offsets, a fixed 4-byte NOP size, `JUMP_LABEL_TYPE` by word size, and inline `arch_static_branch*()` asm-goto helpers; the macro is also shared with Rust. Integration is runtime code patching for static keys; alignment via `PTRLOG` is an important ABI detail.
