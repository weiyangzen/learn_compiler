# Research: sources/bpf-next/arch/riscv/include/asm/vdso/gettimeofday.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/vdso/gettimeofday.h`
VDSO time fallback syscall wrappers plus hardware counter read. It provides inline `gettimeofday_fallback`, `clock_gettime_fallback`, `clock_getres_fallback` under generic vsyscall support, and `__arch_get_hw_counter()` implemented as `csr_read(CSR_TIME)`. Study note: unlike some archs, no surrounding fences are used because reading TIME may trap to M-mode.
