# Research: sources/bpf-next/arch/riscv/include/asm/text-patching.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/text-patching.h`
Public interface for instruction/text patching. It declares `patch_insn_write`, `patch_text_nosync`, `patch_text_set_nosync`, `patch_text`, and `riscv_patch_in_stop_machine`. Integration role is alternatives, runtime constants, probes, and live patch-like code mutation; risk is global because callers must manage synchronization and icache visibility correctly.
