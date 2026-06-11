# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn301/dcn301_fpu.h

Source group: `group-001405-52b077ae470b`
Grouped report: `Docs/researches/groups/group-001405-52b077ae470b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn301/dcn301_fpu.h`
- Purpose: declarations for the DCN301 FPU-side setup/calculation helpers.
- Important symbols: initialization/update entry points `dcn301_fpu_init_soc_bounding_box()` and `dcn301_fpu_update_bw_bounding_box()`, WM range programming helper `dcn301_fpu_set_wm_ranges()`, and full WM/DLG calculation entry `dcn301_fpu_calculate_wm_and_dlg()`.
- Dependencies: uses opaque external struct types from the wider display stack; no local includes are shown here.
- Integration role: header used by DCN301 resource/clock code to access the FPU-contained DML operations.
- Risks: interface exposes mutable SoC-global behavior without documenting thread/lifetime assumptions.
- Study notes: the public surface is small; most DCN301-specific behavior lives in the `.c` globals and helper routines.
