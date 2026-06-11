# Research: sources/binutils-gdb/bfd/elf64-amdgcn.c

Source group: `group-000122-5b1d56fe730d`
Grouped report: `Docs/researches/groups/group-000122-5b1d56fe730d_research.md`

## `sources/binutils-gdb/bfd/elf64-amdgcn.c`
- Purpose: minimal AMDGCN ELF backend that mainly identifies valid AMDGPU ELF objects and binds them to the AMDGCN architecture.
- Important symbols/configuration: `elf64_amdgcn_object_p` checks `EM_AMDGPU`, rejects deprecated HSA ABI objects with `EI_ABIVERSION < ELFABIVERSION_AMDGPU_HSA_V3`, extracts the GPU model from `EF_AMDGPU_MACH`, and rejects non-GCN AMDGPU variants below `EF_AMDGPU_MACH_AMDGCN_MIN`.
- Dependencies: uses AMDGPU ELF constants from `elf/amdgpu.h` and the generic `elf64-target.h` target template.
- Integration role: this backend is mostly a format discriminator/registrar for `elf64-amdgcn`; relocation handling is delegated to default “no special reloc” paths.
- Risks: old HSA-v2 objects are explicitly unsupported; the code assumes machine selection comes from `e_flags`, so alternate encodings are intentionally rejected.
- Study notes: this file is much closer to a target declaration than a linker backend; the meaningful logic is almost entirely in `object_p`.
