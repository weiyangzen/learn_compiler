# Research: sources/bpf-next/drivers/platform/x86/intel_scu_ipcutil.c

Source group: `group-003088-68fd7b375601`
Grouped report: `Docs/researches/groups/group-003088-68fd7b375601_research.md`

## `sources/bpf-next/drivers/platform/x86/intel_scu_ipcutil.c`
Purpose: character-device utility wrapper exposing SCU IPC register access to userspace via ioctls. Important symbols: global `scu`, `scu_lock`, ioctl command numbers for read/write/update, `struct scu_ipc_data`, `scu_reg_access()`, and `scu_ipc_ioctl()` gated by `CAP_SYS_RAWIO`. Dependencies/integration: depends entirely on the core SCU IPC provider through `intel_scu_ipc_dev_get()/put()` and vector/single-register helpers; registers a dynamic major under device name `intel_mid_scu`. Risks/study notes: only one open is allowed at a time; ioctl command values are bare integers rather than `_IO*()` encodings, so ABI is narrow and legacy; the wrapper preserves the provider’s hardware limit by rejecting counts `0`, `3`, and `>4`.
