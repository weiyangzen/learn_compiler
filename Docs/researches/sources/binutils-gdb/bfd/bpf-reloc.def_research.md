# Research: sources/binutils-gdb/bfd/bpf-reloc.def

Source group: `group-000088-c1705499372f`
Grouped report: `Docs/researches/groups/group-000088-c1705499372f_research.md`

## `sources/binutils-gdb/bfd/bpf-reloc.def`
- Purpose: declarative relocation table fragment for BPF ELF relocation howtos.
- Important symbols/configuration: `BPF_HOWTO(...)` entries for `R_BPF_NONE`, `R_BPF_64_64`, `R_BPF_64_ABS32`, `R_BPF_64_ABS64`, `R_BPF_64_32`, `R_BPF_GNU_64_16`, `R_BPF_64_NODYLD32`; all use `bpf_elf_generic_reloc` as the special function.
- Dependencies: consumed by surrounding BPF backend code that defines `BPF_HOWTO`, `MINUS_ONE`, and overflow handlers; tied to ELF relocation semantics.
- Integration role: centralizes relocation metadata such as field width, PC-relative behavior, masks, overflow policy, and whether relocation is partial-inplace.
- Risks: comments note compatibility handling for LLVM-generated `R_BPF_64_NODYLD32`; incorrect masks/bit positions here would corrupt relocation encoding globally.
- Study notes: this file is data, not algorithm. Read it alongside the backend’s relocation dispatcher to see how each enum maps to these howto descriptors.
