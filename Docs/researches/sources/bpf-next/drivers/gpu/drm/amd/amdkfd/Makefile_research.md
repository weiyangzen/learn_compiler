# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/Makefile

Source group: `group-001367-c8fa83507eb0`
Grouped report: `Docs/researches/groups/group-001367-c8fa83507eb0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/Makefile`

- Purpose: build manifest for the AMDKFD subsystem.
- Important symbols/config: `AMDKFD_FILES` enumerates the object list, including core device/process/queue code, per-generation MQD/packet/device queue managers, interrupt processors, topology/debug code, and optional `kfd_debugfs.o`, `kfd_svm.o`, `kfd_migrate.o`.
- Dependencies: conditional additions are keyed off `CONFIG_DEBUG_FS` and `CONFIG_HSA_AMD_SVM`.
- Integration role: shows the compilation topology of KFD and which generation-specific sources exist (`*_cik`, `*_vi`, `*_v9`, `*_v10`, `*_v11`, `*_v12`, `*_v12_1`).
- Risks: build manifests are easy to drift from Kconfig expectations; missing an object here silently drops support paths. The file also reveals that VI still has dedicated KFD queue/packet management backends.
- Study notes: this is a good orientation file for subsystem boundaries and per-generation specialization before reading individual AMDKFD sources.
