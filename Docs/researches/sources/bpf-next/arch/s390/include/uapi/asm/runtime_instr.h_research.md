# Research: sources/bpf-next/arch/s390/include/uapi/asm/runtime_instr.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/uapi/asm/runtime_instr.h`
Defines the user-visible runtime-instrumentation control block layout, control bits, and inline load/store instruction wrappers. It is the binary contract consumed by the kernel wrapper in `asm/runtime_instr.h`; packed/aligned layout and raw instruction encoding are the critical aspects.
