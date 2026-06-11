# Research: sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_dp.h

Source group: `group-001846-8a9b55e4a612`
Grouped report: `Docs/researches/groups/group-001846-8a9b55e4a612_research.md`

## `sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_dp.h`
- Purpose: exported DP controller API for subsystem peers.
- Important symbols: vblank enable/disable, probe/remove, and audio control helpers.
- Dependencies: forward declarations only.
- Integration role: consumed by KMS, audio, and subsystem top-level code.
- Risks: thin API only.
- Study notes: audio helpers intentionally live behind the DP block because audio clocks/N/M values depend on current link mode.
