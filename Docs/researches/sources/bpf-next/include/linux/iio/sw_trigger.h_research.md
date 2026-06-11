# Research: sources/bpf-next/include/linux/iio/sw_trigger.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/iio/sw_trigger.h`
Purpose: configfs-facing interface for software IIO triggers.  
Important symbols: `struct iio_sw_trigger_type`, `struct iio_sw_trigger`, `struct iio_sw_trigger_ops`, registration APIs, create/destroy helpers, and `module_iio_sw_trigger_driver()`.  
Dependencies/integration: parallels `sw_device.h` but for trigger objects; integrates with the IIO trigger subsystem and configfs.  
Risks/study notes: same lifecycle caveat as software devices; the trigger object wraps an actual `struct iio_trigger`, so correct separation between trigger core state and configfs container matters.
