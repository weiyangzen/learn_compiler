# Research: sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_power_floor.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_power_floor.c`
- Purpose: tracks and exposes “power floor” notifications when hardware has reduced power to its minimum permitted level.
- Key symbols: status bit `SOC_POWER_FLOOR_STATUS`; `proc_thermal_power_floor_set_state()` toggles mailbox interrupt enable; `proc_thermal_check_power_floor_intr()` and `_intr_callback()` split hardirq detection from threaded sysfs notification.
- Dependencies/integration: mailbox interrupt config helper, shared SOC interrupt-status MMIO offset, sysfs notify on `"power_limits/power_floor_status"`.
- Risks/study notes: enable state is a single static global, not per device; callback is notification-only and expects userspace to re-read sysfs for details.
