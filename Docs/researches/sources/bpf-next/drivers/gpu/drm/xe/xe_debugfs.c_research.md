# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_debugfs.c

Source group: `group-001832-e868ca13ed30`
Grouped report: `Docs/researches/groups/group-001832-e868ca13ed30_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_debugfs.c`
- Purpose: registers runtime debugfs visibility and tuning knobs for the Xe device.
- Important symbols/configuration: info dump handlers (`info`, `sriov_info`, `workaround_info`), Battlemage residency readers, `forcewake_all`, writable controls for `wedged_mode`, page reclaim HW assist, atomic SVM timeslice, LR/PF min run periods, and late binding disable.
- Dependencies: DRM debugfs helpers, PM runtime guards, MMIO/telemetry, forcewake, GT/tile/debugfs submodules, PXP/PSMI/SR-IOV debugfs, TTM manager debugfs.
- Integration role: operational/debug surface for observing device topology/workarounds and adjusting selected runtime policies or test knobs without changing core code paths.
- Risks: writable debugfs files directly mutate live device policy (`wedged_mode`, time slices, late binding, reclaim assist). Some files are conditionally present only on specific hardware or config modes.
- Study notes: `wedged_mode` is the most semantically important knob because it changes reset policy and the conditions under which the driver wedges the device.
