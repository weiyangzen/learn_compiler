# Research: sources/bpf-next/arch/microblaze/include/asm/unistd.h

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/unistd.h`
Kernel-side syscall feature selector: it includes the generated UAPI numbers and sets `__ARCH_WANT_*` knobs that tell generic syscall code which legacy/stat/time/socketcall variants MicroBlaze still exposes. Integration is with the syscall table/build-generated headers; the main risk is ABI drift if these wants stop matching `syscall.tbl` and compat behavior.
