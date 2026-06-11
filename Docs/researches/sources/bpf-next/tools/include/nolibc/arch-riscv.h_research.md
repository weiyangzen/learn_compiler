# Research: sources/bpf-next/tools/include/nolibc/arch-riscv.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/arch-riscv.h`
Purpose: RISC-V syscall ABI glue and startup stub.

Important symbols/configuration: `ecall`-based `__nolibc_syscall0..6`, `_start()` initializes `gp` with `lla __global_pointer$` under `.option norelax`.

Dependencies/integration: feeds all generic nolibc wrappers on RISC-V.

Risks/study notes: `gp` initialization is essential for position-independent small-data accesses; omission would break runtime in subtle ways.
