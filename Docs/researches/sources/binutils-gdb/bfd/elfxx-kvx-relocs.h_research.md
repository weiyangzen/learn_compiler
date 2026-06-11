# Research: sources/binutils-gdb/bfd/elfxx-kvx-relocs.h

Source group: `group-000134-dcc119a6ffea`
Grouped report: `Docs/researches/groups/group-000134-dcc119a6ffea_research.md`

## `sources/binutils-gdb/bfd/elfxx-kvx-relocs.h`
- Purpose: static relocation HOWTO table for the KVX ELF backend, enabled under `KVX_KV3_V1_KV3_V2_KV4_V1`.
- Important symbols/configuration: `elf_kvx_howto_table[]` is a large compile-time enumeration of KVX relocation formats. Each `HOWTO` entry specifies overflow policy, field width, right shift, bit position, masks, PC-relative behavior, and whether the relocation is effectively data or instruction-field oriented.
- Relocation coverage visible here: absolute integer relocations (`R_KVX_8/16/32/64`), PC-relative branches and split forms, GOT/GOTOFF/GOTADDR families, dynamic linker relocations (`GLOB_DAT`, `COPY`, `JMP_SLOT`, `RELATIVE`), and multiple TLS models (`DTPMOD`, `DTPOFF`, `GD`, `LD`, `IE`, `LE`, `TPOFF`).
- Dependencies: uses generic BFD relocation functions and policies such as `bfd_elf_generic_reloc`, `complain_overflow_signed`, `complain_overflow_unsigned`, and `complain_overflow_dont`; concrete relocation constants must come from KVX ELF definitions not shown here.
- Integration role: this table is the declarative relocation schema consumed by KVX backend code. It defines the ABI-visible encoding contract for how relocations map into instruction fields and data objects.
- Risks: the file is entirely table-driven, so errors in masks, shifts, or `pc_relative` flags would silently misencode relocations; many split relocations use `complain_overflow_dont`, pushing correctness burden onto higher-level coordination rather than the HOWTO alone.
- Study notes: the fastest way to read this file is by grouping entries by addressing mode family rather than linearly. The `dst_mask` and `bitpos/rightshift` combinations are the most important fields for understanding actual instruction encoding.
