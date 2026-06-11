# Research: sources/bpf-next/drivers/mfd/intel-m10-bmc-core.c

Source group: `group-002290-f3c9eac0a4b1`
Grouped report: `Docs/researches/groups/group-002290-f3c9eac0a4b1_research.md`

## `sources/bpf-next/drivers/mfd/intel-m10-bmc-core.c`
Purpose: common Intel MAX 10 BMC support shared by transport drivers, mainly synchronized system-register access, sysfs exposure, firmware-state gating, and MFD child registration.  
Important symbols/configuration: `m10bmc_fw_state_set()`, `m10bmc_sys_read()`, and `m10bmc_sys_update_bits()` guard handshake ranges during secure update with `bmcfw_lock`; sysfs attributes export BMC/fw versions and MAC data via `m10bmc_dev_groups`.  
Dependencies/integration: relies on `struct intel_m10bmc` / platform info from `<linux/mfd/intel-m10-bmc.h>`, `regmap`, and `devm_mfd_add_devices()`; transport drivers populate `regmap`, `dev`, and platform descriptor before calling `m10bmc_dev_init()`.  
Risks/study notes: access blocking only applies when `handshake_sys_reg_nranges > 0`; callers must handle `-EBUSY` during secure update windows.
