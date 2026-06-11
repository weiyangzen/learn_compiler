# Research: sources/bpf-next/arch/riscv/include/asm/uaccess.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/uaccess.h`
Core user-memory access implementation for RISC-V. It handles pointer untagging via SUPM, SUM-bit enable/disable, scalar `get_user`/`put_user`, raw copy helpers, clear/strlen/strncpy, unsafe access macros, and unaligned fallback paths using memcpy-style helpers and exception tables. This is central to syscall, signal, and procfs/user ABI paths; major study points are explicit SUM toggling and the careful asm-goto/extable fault model, especially on RV32 64-bit-value accesses.
