# Research: sources/bpf-next/include/uapi/linux/i2o-dev.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/i2o-dev.h`
Purpose: Comprehensive UAPI for I2O controller management, parameter access, software download/upload, event handling, and topology tables.
Important symbols: ioctl definitions `I2OGETIOPS` through `I2OPASSTHRU`, command structs (`i2o_cmd_*`), event structs, HRT/LCT/status table structs, class/subclass constants, event indicator bits, and vendor/software-module IDs.
Dependencies/integration: Includes ioctl/types headers; used by userspace management utilities talking to I2O control devices and parsing controller topology/state.
Risks/study notes: Many structs contain raw user pointers and bitfields, which complicates compat handling. This is a legacy, broad-surface ABI with many embedded protocol tables; exact field layout is critical.
