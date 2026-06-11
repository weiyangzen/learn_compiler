# Research: sources/bpf-next/arch/s390/include/asm/module.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/module.h`
s390 module-loader metadata. `mod_arch_specific` tracks GOT/PLT offsets/sizes, per-symbol GOT/PLT info, and ftrace hotpatch trampoline reservation when enabled; `find_section()` scans ELF section headers by name. Integration is with module relocation/ftrace plumbing; risk centers on loader-maintained offsets and trampoline allocation matching linker reservations from `ftrace.lds.h`.
