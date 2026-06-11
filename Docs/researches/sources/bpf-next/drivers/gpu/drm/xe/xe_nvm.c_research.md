# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_nvm.c

Source group: `group-001840-0e26f3e08653`
Grouped report: `Docs/researches/groups/group-001840-0e26f3e08653_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_nvm.c`
- Purpose: registers an auxiliary NVM device for internal GSC/flash access on supported platforms.
- Important symbols/configuration: platform-specific helpers `xe_nvm_non_posted_erase()` and `xe_nvm_writable_override()` read MMIO/PCODE/HECI bits; `xe_nvm_init()` allocates `intel_dg_nvm_dev`, fills two BAR resource windows (`GEN12_GUNIT_NVM_*`, `GEN12_DEBUG_NVM_*`), sets region metadata, and registers an `auxiliary_device`; `xe_nvm_fini()` tears it down.
- Dependencies/integration/risks: gated by `xe->info.has_gsc_nvm` and disabled for SR-IOV VFs; correctness depends on platform-specific register choices and BAR offset calculations, and unknown platforms currently log an error and treat writable override conservatively.
