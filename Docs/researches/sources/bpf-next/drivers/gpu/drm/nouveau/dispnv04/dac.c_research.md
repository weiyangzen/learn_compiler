# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/dac.c

Source group: `group-001727-59051c4729e3`
Grouped report: `Docs/researches/groups/group-001727-59051c4729e3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/dac.c`
- Purpose: Analog DAC encoder support, including connector load detection, mode setup, DPMS, save/restore, and DAC clock ownership management.
- Important symbols/config: Detection paths split between `nv04_dac_detect()` and `nv17_dac_detect()` with helpers like `sample_load_twice()` and `nv17_dac_sample_load()`; mode hooks include `nv04_dac_prepare()`, `nv04_dac_mode_set()`, `nv04_dac_commit()`, and `nv04_dac_dpms()`. `nv04_dac_update_dacclk()` and `nv04_dac_in_use()` coordinate shared DAC resources.
- Dependencies/integration: Uses DCB output descriptors, GPIO helpers, RAMDAC/VGA register access, and DRM encoder helper callbacks; integrates with the CRTC/connector stack via `nv04_dac_create()`.
- Risks/study notes: Load detection is timing-sensitive, analog, and full of empirically chosen thresholds/timeouts; DAC sharing on GF4-era hardware is explicitly tracked and can cause conflicts if ownership accounting is wrong.
