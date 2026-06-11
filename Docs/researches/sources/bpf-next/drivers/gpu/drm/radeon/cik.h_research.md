# Research: sources/bpf-next/drivers/gpu/drm/radeon/cik.h

Source group: `group-001775-db5efca7d102`
Grouped report: `Docs/researches/groups/group-001775-db5efca7d102_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/cik.h`
- Private CIK-facing header that exposes a small control surface for Sea Islands support inside the Radeon driver: RLC safe-mode entry/exit, MC microcode loading, clock-gating updates, CP PG table init, CSB extraction, and SDMA lifecycle hooks.
- Important symbols are function prototypes only: `cik_enter_rlc_safe_mode`, `cik_exit_rlc_safe_mode`, `ci_mc_load_microcode`, `cik_update_cg`, `cik_gpu_check_soft_reset`, `cik_init_cp_pg_table`, `cik_get_csb_size`, `cik_get_csb_buffer`, `cik_sdma_resume`, `cik_sdma_enable`, `cik_sdma_fini`.
- Dependency surface is intentionally narrow: only a forward declaration of `struct radeon_device`; integer and `bool` types must come from includers.
- Integration role is as the cross-file contract between generic Radeon code and CIK-specific implementation units such as SDMA, microcode, reset, and power-management code.
- Risk: the header does not encode call ordering or state preconditions; correctness depends on callers knowing when engines must be halted, when microcode is loaded, and when safe mode is required.
- Study note: use this as the entry map for CIK support, then locate definitions to understand which subsystems are actually implemented versus only declared.
