# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_baco.c

Source group: `group-001585-3a265e9f0a8a`
Grouped report: `Docs/researches/groups/group-001585-3a265e9f0a8a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_baco.c`
- Purpose: BACO support helpers for SMU7-era ASICs.
- Important symbols:
  - `smu7_get_bamaco_support()` checks platform cap `PHM_PlatformCaps_BACO` and a BIF fuse strap to decide support.
  - `smu7_baco_get_state()` reads `mmBACO_CNTL` to report `BACO_STATE_IN/OUT`.
  - `smu7_baco_set_state()` dispatches to ASIC-specific implementations (`tonga_baco_set_state`, `fiji_baco_set_state`, `polaris_baco_set_state`, optionally `ci_baco_set_state`).
- Dependencies: ASIC-specific BACO modules, SMU/BIF register headers, `amdgpu.h`, `hwmgr.h`.
- Integration role: thin feature shim that hides per-ASIC BACO entry/exit details from higher-level power management code.
- Risks/study notes: support is capability- and ASIC-gated; unsupported chips return `-EINVAL`, so callers need fallback behavior.
