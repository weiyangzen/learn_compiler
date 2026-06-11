# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_huc.c

Source group: `group-001684-5651ab69e2b9`
Grouped report: `Docs/researches/groups/group-001684-5651ab69e2b9_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_huc.c`
- Purpose: HuC runtime management and authentication orchestration. It handles platform-specific auth state tracking, delayed GSC/MEI/PXP load coordination, status checks, and user-visible load-state reporting.
- Key configuration: delayed-load timeouts `GSC_INIT_TIMEOUT_MS` and `PXP_INIT_TIMEOUT_MS`; auth modes `INTEL_HUC_AUTH_BY_GUC` vs `INTEL_HUC_AUTH_BY_GSC`; per-platform status register selection in `intel_huc_init_early()`.
- Important symbols: `intel_huc_init_early()` initializes firmware state and register definitions; `intel_huc_init()` checks whether hardware expects GSC vs DMA load and allocates `heci_pkt` for GSCCS auth paths; `intel_huc_auth()` dispatches GuC or GSCCS auth; `intel_huc_wait_for_auth_complete()` polls status with retry logging; `intel_huc_update_auth_status()` starts delayed waiting for GSC-authenticated firmware.
- Dependencies: uses runtime PM/MMIO access, GuC auth entrypoint (`intel_guc_auth_huc`), GSCCS auth helper (`intel_huc_fw_auth_via_gsccs`), PXP/MEI notifier flow, RPS frequency reads for timeout diagnostics, and `intel_uc_fw` state machine helpers.
- Integration role: sits under `intel_uc.c` as the HuC portion of uC bring-up. Its delayed-load fence is meant to stall user submissions until late GSC/PXP-based authentication completes.
- Risks: platform matrix is complex. The logic branches on graphics generation, DG2 vs MTL+, presence of GSC headers, MEI module availability, and whether full vs partial auth is expected. Timer/notifier races and resume/suspend transitions are explicitly managed and are likely regression hotspots.
- Study notes: read `check_huc_loading_mode()` first to understand expected load/auth path, then `intel_huc_update_auth_status()` plus delayed-load helpers to see how asynchronous GSC authentication is surfaced.
