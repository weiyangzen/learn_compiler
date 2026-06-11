# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_migrate.h

Source group: `group-001371-2afa3426d688`
Grouped report: `Docs/researches/groups/group-001371-2afa3426d688_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_migrate.h`
- Purpose: public declarations for SVM migration support when `CONFIG_HSA_AMD_SVM` is enabled.
- Important symbols: `enum MIGRATION_COPY_DIR`, `svm_migrate_to_vram`, `svm_migrate_vram_to_ram`, `svm_migrate_addr_to_pfn`.
- Dependencies: guarded by `CONFIG_HSA_AMD_SVM`; imports MM and KFD/SVM types.
- Integration role: exposes the migration entry points used by the rest of KFD SVM code and fault handlers.
- Risks: no stub declarations for disabled builds beyond the preprocessor guard, so callers must also be conditionally compiled.
- Study notes: minimal header; most policy and complexity live entirely in `kfd_migrate.c`.
