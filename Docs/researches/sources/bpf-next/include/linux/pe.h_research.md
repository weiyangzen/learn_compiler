# Research: sources/bpf-next/include/linux/pe.h

Source group: `group-003797-5b43a7935ae7`
Grouped report: `Docs/researches/groups/group-003797-5b43a7935ae7_research.md`

## `sources/bpf-next/include/linux/pe.h`
- Provides PE/COFF and EFI-stub constants plus C struct definitions for parsing EFI-bootable Linux kernel images and generic PE binaries.
- Important symbols include EFI stub versioning (`LINUX_EFISTUB_*`), PE/DOS magic constants, large sets of machine/section/debug/subsystem flags, and the on-disk header structs (`mz_hdr`, `pe_hdr`, `pe32_opt_hdr`, `pe32plus_opt_hdr`, `data_directory`, `section_header`, `win_certificate`, relocation enums).
- Dependencies are minimal (`linux/types.h`), which makes this a shared format header rather than an implementation file.
- Integration role: consumers can inspect kernel EFI images, verify certificates, decode section tables, and interpret architecture-specific relocation metadata.
- Risks and study notes: these structs are not marked `__packed`, so blindly casting raw file bytes is fragile on unusual ABIs or alignment-sensitive code; careful parsers should validate offsets/sizes and handle endianness explicitly. Study `pe32_opt_hdr` vs `pe32plus_opt_hdr` separately because their layouts diverge.
