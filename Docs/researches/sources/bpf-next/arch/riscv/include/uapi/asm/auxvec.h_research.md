# Research: sources/bpf-next/arch/riscv/include/uapi/asm/auxvec.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/uapi/asm/auxvec.h`
RISC-V userspace auxv constants. It defines `AT_SYSINFO_EHDR`, cache-info auxvec slots, `AT_VECTOR_SIZE_ARCH=10`, and `AT_MINSIGSTKSZ=51`. Integration role is ELF process startup ABI; cache geometry semantics are documented in comments.
