# Research: sources/bpf-next/include/uapi/linux/elf-em.h

Source group: `group-003869-f5816dcce4f5`
Grouped report: `Docs/researches/groups/group-003869-f5816dcce4f5_research.md`

## `sources/bpf-next/include/uapi/linux/elf-em.h`
- Machine-architecture number registry for ELF `e_machine`, including mainstream architectures plus Linux-specific/interim values like `EM_BPF`, `EM_ALPHA`, and old Cygnus/S390 aliases.
- This is foundational binary-tooling metadata used by loaders, linkers, and parsers; study it as a constant table, with the main caveat being legacy/interim values that may need compatibility treatment.
