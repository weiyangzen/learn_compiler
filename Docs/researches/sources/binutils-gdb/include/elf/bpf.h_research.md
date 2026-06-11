# Research: sources/binutils-gdb/include/elf/bpf.h

Source group: `group-000480-6078ca59446e`
Grouped report: `Docs/researches/groups/group-000480-6078ca59446e_research.md`

## `sources/binutils-gdb/include/elf/bpf.h`
Purpose: minimal Linux eBPF ELF header defining a small relocation set and one `e_flags` mask for ISA versioning. Important symbols are `R_BPF_64_*`, the reserved-but-documented `R_BPF_64_NODYLD32`, `R_BPF_GNU_64_16`, and `EF_BPF_CPUVER`. Dependencies/integration: includes `elf/reloc-macros.h`; used by BFD-side BPF readers/writers to classify relocations and record CPU version bits. Risks/study notes: this file explicitly notes LLVM-generated-but-GNU-unused relocation value `4`, so compatibility code must preserve that hole.
