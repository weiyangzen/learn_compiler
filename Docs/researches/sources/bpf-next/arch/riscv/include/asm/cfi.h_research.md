# Research: sources/bpf-next/arch/riscv/include/asm/cfi.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/cfi.h`
Exposes RISC-V handling for Clang CFI failures and defines `__bpfcall` when `CONFIG_CFI` is enabled. The important point is the fallback stub returning `BUG_TRAP_TYPE_NONE`, so consumers can compile unconditionally.
