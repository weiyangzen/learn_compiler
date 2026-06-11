# Research: sources/binutils-gdb/include/elf/amdgpu.h

Source group: `group-000479-709279ccb789`
Grouped report: `Docs/researches/groups/group-000479-709279ccb789_research.md`

## `sources/binutils-gdb/include/elf/amdgpu.h`
- Purpose: AMDGPU ELF ABI constants for BFD, including HSA ABI versions, machine IDs, feature flags, note types, and relocation numbers.
- Important symbols/configuration: `ELFABIVERSION_AMDGPU_HSA_V*`; machine mask `EF_AMDGPU_MACH` and large `EF_AMDGPU_MACH_AMDGCN_*` catalog including generic families; feature bits for v3/v4/v6 code objects (`XNACK`, `SRAMECC`, generic-version field); note `NT_AMDGPU_METADATA`; relocation enum `R_AMDGPU_*`.
- Dependencies: includes `elf/reloc-macros.h`.
- Integration role: central constant table used by ELF readers/writers and toolchain components to interpret AMDGPU object headers, identify GPU targets, and apply relocations.
- Risks: many machine codes are architecture-generation specific and easy to misclassify; feature-bit interpretation depends on ABI version; comments point to LLVM docs as the semantic authority, so numeric definitions alone are not enough for full behavior.
- Study notes: separate concerns into header ABI versioning, machine identification, and feature subfields. The relocation set here is small compared to the machine catalog; the header metadata is the more important part of this file.
