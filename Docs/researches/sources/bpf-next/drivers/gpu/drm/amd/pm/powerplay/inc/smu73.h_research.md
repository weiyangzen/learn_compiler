# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu73.h

Source group: `group-001593-a128dcde31a7`
Grouped report: `Docs/researches/groups/group-001593-a128dcde31a7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu73.h`
Purpose: common SMU7.3 header for another ASIC generation, keeping the same broad role as `smu72.h` while changing some data encodings and adding AVFS/VFT support.

Important symbols/configuration: `SMU73_MAX_LEVELS_*`, `SMU73_PIDController`, `SMU7_LocalDpmScoreboard` with FPS/LED tracking, packed `SMU_VoltageLevel` bitfield encoding via `VDDC_MASK`/`VDDCI_MASK`/`PHASES_MASK`, `SMU73_SoftRegisters`, `SMU73_Firmware_Header`, clock-gating and VR config masks, `AgmAvfsData_t`, `VFT_TABLE_t`, and AVFS-related enums.

Dependencies/integration role: base include for `smu73_discrete.h`; firmware header offsets again expose how host code finds DPM/fan/fuse/clock-stretcher/VFT tables inside firmware.

Risks: switching `SMU_VoltageLevel` from struct form in SMU72 to packed `uint32_t` here is a major semantic hazard; comments use C++-style `//` and inconsistent formatting, which hints at manual forward-porting; pointer fields remain inside packed scoreboards, so host-only use must stay clearly separated from firmware-resident data.

Study notes: the packed voltage format is the most important delta from SMU72. AVFS/VFT types introduced here foreshadow the larger AVFS tables in SMU74/75.
