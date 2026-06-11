# Research: sources/bpf-next/drivers/fpga/dfl-fme-main.c

Source group: `group-001301-c6092ad3f847`
Grouped report: `Docs/researches/groups/group-001301-c6092ad3f847_research.md`

## `sources/bpf-next/drivers/fpga/dfl-fme-main.c`
- Purpose: main DFL FME character device and feature driver, exposing top-level FME sysfs, hwmon subfeatures, and ioctl dispatch for port assignment/release and subfeature operations.
- Important symbols: header sysfs attributes (`ports_num`, `bitstream_id`, `bitstream_metadata`, `cache_size`, `fabric_version`, `socket_id`); feature tables include PR mgmt, global errors, thermal, power, and perf.
- Dependencies/integration: registers feature ops and file ops with DFL core; thermal/power features create hwmon devices, while FME open/release manage device-use counts and IRQ triggers.
- Risks/study notes: ioctl surface is thin and mostly delegated; `fme_dev_init()` only allocates private `struct dfl_fme`, with region/bridge/mgr children created later by PR management feature init.
- Study notes: hwmon scaling uses `MILLI` for temperature and `MICRO` for power, matching Linux hwmon unit conventions.
