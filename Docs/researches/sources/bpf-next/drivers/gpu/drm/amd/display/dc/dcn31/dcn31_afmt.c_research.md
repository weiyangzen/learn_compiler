# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn31/dcn31_afmt.c

Source group: `group-001395-59d8b5212605`
Grouped report: `Docs/researches/groups/group-001395-59d8b5212605_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn31/dcn31_afmt.c`
- Purpose: DCN31 audio formatter wrapper adding AFMT memory power management on top of reused DCN3 audio setup logic.
- Important symbols: `dcn31_afmt_funcs` mostly forwards to `afmt3_*` helpers, with local `afmt31_powerdown()` and `afmt31_poweron()` toggling `AFMT_MEM_PWR_{DIS,FORCE}` when `debug.enable_mem_low_power.bits.afmt` is enabled. `afmt31_construct()` installs callbacks and register tables.
- Dependencies/integration: Includes `dcn30/dcn30_afmt.h`, `dcn31_afmt.h`, `dc/dc.h`, and `reg_helper.h`; integrates with `struct afmt`.
- Risks/study notes: Power sequencing is gated by a debug flag, so call sites must tolerate no-op behavior. The code assumes AFMT memory power state control is safe to change without extra synchronization.
