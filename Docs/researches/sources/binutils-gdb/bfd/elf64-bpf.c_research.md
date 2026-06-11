# Research: sources/binutils-gdb/bfd/elf64-bpf.c

Source group: `group-000122-5b1d56fe730d`
Grouped report: `Docs/researches/groups/group-000122-5b1d56fe730d_research.md`

## `sources/binutils-gdb/bfd/elf64-bpf.c`
- Purpose: 64-bit ELF backend for Linux eBPF, with relocation decoding/application for BPF instruction formats and both little- and big-endian target registrations.
- Important symbols/configuration: relocation enum and `bpf_elf_howto_table` are generated from `bpf-reloc.def`; lookup flows are `bpf_index_for_rtype`, `bpf_reloc_type_lookup`, `bpf_reloc_name_lookup`, and `bpf_info_to_howto`. `bpf_elf_relocate_section` handles the important runtime cases: branch/call-style `R_BPF_64_32`, absolute `ABS32/ABS64/NODYLD32`, and split-immediate `R_BPF_64_64` for `lddw`.
- Dependencies: uses `elf/bpf.h`, `libiberty.h`, the shared ELF linker macros, and generated relocation definitions from `bpf-reloc.def`.
- Integration role: `bpf_elf_generic_reloc` is the assembler/install-time relocation helper; it exists because BPF instruction encoding needs custom field placement, especially the 128-bit `lddw` immediate layout. The file also sets REL-only backend policy (`may_use_rel_p = 1`, default RELA disabled).
- Risks: `bpf_index_for_rtype` treats unknown relocation types as unreachable and asserts; relocation code continues after diagnostics via callbacks rather than hard-failing immediately; instruction-field extraction/writing is highly format-specific, so bitfield mistakes would corrupt bytecode.
- Study notes: the backend distinguishes ELF target endianness names (`elf64-bpfle`/`elf64-bpfbe`), but relocation installation is intentionally custom rather than generic BFD logic. PC-relative BPF relocation is expressed in 64-bit instruction words, not bytes.
