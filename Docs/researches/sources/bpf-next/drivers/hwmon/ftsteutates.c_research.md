# Research: sources/bpf-next/drivers/hwmon/ftsteutates.c

Source group: `group-001883-c9b2b972bfb2`
Grouped report: `Docs/researches/groups/group-001883-c9b2b972bfb2_research.md`

## `sources/bpf-next/drivers/hwmon/ftsteutates.c`
- Purpose: I2C hwmon + watchdog driver for Fujitsu Technology Solutions “Teutates” system-monitoring controller, using the newer `hwmon_ops`/channel-info API instead of hand-built sysfs attributes.
- Important symbols/configuration: paged register access is central (`FTS_PAGE_SELECT_REG`, `fts_read_byte()/fts_write_byte()`); fixed sensor counts are `16` temps, `8` fans, `4` voltage inputs; `struct fts_data` stores cached sensor state plus a `watchdog_device`.
- Dependencies: SMBus byte operations, hwmon core with `hwmon_chip_info`, generic watchdog framework (`watchdog_ops`, `devm_watchdog_register_device()`), bit math for source mappings, and jiffies-based cache aging.
- Integration role: `detect()` validates a specific revision and three signature registers before naming the device; `probe()` checks the BMC-style device ID, registers a hwmon device with visibility/read/write callbacks, then initializes the watchdog based on current hardware timeout/resolution.
- Risks and study notes: cached data becomes valid only when `FTS_DEVICE_STATUS_REG` reports ready, otherwise reads return `-EAGAIN`; sysfs alarm writes are clear-only and implemented by setting bit 0 in per-sensor control registers, then forcing cache invalidation; page switching happens on every register access, so any future batching or locking changes must preserve page semantics.
