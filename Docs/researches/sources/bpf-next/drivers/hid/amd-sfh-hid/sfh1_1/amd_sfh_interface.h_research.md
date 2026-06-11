# Research: sources/bpf-next/drivers/hid/amd-sfh-hid/sfh1_1/amd_sfh_interface.h

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/amd-sfh-hid/sfh1_1/amd_sfh_interface.h`
Defines SFH 1.1 shared-memory layout, command/response formats, sensor indices, and sensor data structs for accelerometer/gyro/mag/ALS/HPD/op-mode. Integration role is to document the firmware-visible ABI behind `vsbase` and the 1.1 command registers. Risk/study point: `MAX_IDX = 15` is not a count of active sensors but a loop bound tied to sparse indices, so it needs to be read as protocol layout rather than array size intuition.
