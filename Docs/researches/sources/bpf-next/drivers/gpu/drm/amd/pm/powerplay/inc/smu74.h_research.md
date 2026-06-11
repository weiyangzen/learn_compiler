# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu74.h

Source group: `group-001593-a128dcde31a7`
Grouped report: `Docs/researches/groups/group-001593-a128dcde31a7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu74.h`
Purpose: common SMU7.4 header for a later discrete generation, keeping the SMU7 family ABI concepts while adding more AVFS-related firmware-header offsets and clock-gating bits.

Important symbols/configuration: `SMU74_MAX_LEVELS_*`, `SMU74_PIDController`, scoreboards similar to SMU73, packed `SMU_VoltageLevel`, `SMU74_SoftRegisters` with `AllowMvddSwitch` and `Activity_Weight`, `SMU74_Firmware_Header` with new `VftTable`, `AvfsTable`, `AvfsCksOffGbvTable`, `AvfsMeanNSigma`, `AvfsSclkOffsetTable`, plus AVFS helper structs (`AVFS_Margin_t`, `GB_VDROOP_TABLE_t`, `AVFS_meanNsigma_t`, `AVFS_Sclk_Offset_t`).

Dependencies/integration role: included by `smu74_discrete.h`; also pulled in indirectly by `smu7_common.h`. It defines the binary-table directory for firmware images and shared controller/telemetry building blocks.

Risks: many near-duplicate macros between SMU73/74/75 increase drift risk; packed voltage encoding still relies on external bit-mask discipline; firmware header field growth means older tooling could misread later images if keyed only by offsets.

Study notes: compare the firmware header to SMU73 and SMU75: SMU74 is the point where AVFS-related tables become first-class firmware sections rather than just fuse payload extensions.
