# Research: sources/bpf-next/drivers/misc/genwqe/card_sysfs.c

Source group: `group-002304-ef2de321089c`
Grouped report: `Docs/researches/groups/group-002304-ef2de321089c_research.md`

## `sources/bpf-next/drivers/misc/genwqe/card_sysfs.c`
- Purpose: sysfs attributes for card identity, state, timers, temperature, bitstream selection, and reload requests.
- Important symbols/configuration: read-only attributes include `status`, `appid`, `version`, `type`, `tempsens`, `freerunning_timer`, `queue_working_time`, `base_clock`, `curr_bitstream`; writable PF-only controls are `next_bitstream` and `reload_bitstream`. `genwqe_is_visible()` hides privileged attributes from VFs.
- Dependencies/integration: reads MMIO via `__genwqe_readq()`, uses cached `cd->softreset`, and is installed through `device_create_with_groups()` in `card_dev.c`.
- Risks/study notes: writes here change device boot/reload behavior, but the file only sets state/register values and expects broader driver lifecycle to act on them. Comments explicitly document unreliable old CPLD behavior for `curr_bitstream`.
