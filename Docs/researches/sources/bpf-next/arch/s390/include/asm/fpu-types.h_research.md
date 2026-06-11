# Research: sources/bpf-next/arch/s390/include/asm/fpu-types.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/fpu-types.h`
Purpose/role: architecture data structures for user and kernel FPU/vector state. It defines `struct fpu`, `struct kernel_fpu_hdr`, flexible and fixed-size `struct kernel_fpu_*`, and convenience declaration macros for stack allocation.

Dependencies/integration: these layouts are consumed by `fpu.h` save/restore logic and thread state. Study note: `struct fpu` always stores the full vector register file plus FPC, while kernel helpers can request narrower saved ranges.
