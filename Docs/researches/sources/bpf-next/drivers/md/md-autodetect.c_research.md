# Research: sources/bpf-next/drivers/md/md-autodetect.c

Source group: `group-002092-d3e262c5b63d`
Grouped report: `Docs/researches/groups/group-002092-d3e262c5b63d_research.md`

## `sources/bpf-next/drivers/md/md-autodetect.c`
- Purpose: boot-time MD RAID autodetection/setup path for built-in kernels. It parses `raid=` and `md=` kernel command-line parameters, optionally autodetects arrays, and assembles configured arrays once devices are available.
- Important symbols/configuration:
  - `raid_noautodetect`, `raid_autopart`, `md_setup_args[]`, `md_setup_ents`.
  - `md_setup()` parses `md=` definitions:
    - optional `d` prefix for partitionable arrays
    - either explicit level/chunk/non-persistent configuration or “read superblock from listed devices”
    - stores raw device-name list for later execution
  - `md_setup_drive()` resolves device names, allocates `mddev`, locks it, sets `mdu_array_info_s` for non-persistent arrays, adds disks, and calls `do_md_run()`.
  - `raid_setup()` parses `raid=noautodetect|autodetect|partitionable|part`.
  - `autodetect_raid()` waits for device probing and calls `md_autostart_arrays()`.
  - `md_run_setup()` is the public init-time entry point.
- Dependencies/configuration:
  - Uses MD core types/APIs from `md.h`, boot/init helpers, `early_lookup_bdev()`, `init_stat()`, `md_alloc()`, `md_set_array_info()`, `md_add_new_disk()`, and `do_md_run()`.
  - Behavior depends on `CONFIG_MD_AUTODETECT`; otherwise autodetect defaults off.
- Integration role:
  - Separate from DM-zoned, but part of the same `drivers/md` subsystem. It provides early-boot MD assembly before normal userspace tooling exists.
- Risks:
  - Parsing is permissive and legacy-oriented; malformed `md=` strings can silently fall back to “super-block” mode.
  - Device-name resolution mutates the input string in place by replacing commas with `\0`.
  - Boot-time array setup assumes device availability after `wait_for_device_probe()`, but unknown names simply truncate the configured device list.
- Study notes:
  - This is init-only plumbing, not steady-state RAID logic.
  - Useful to compare with modern userspace-driven MD assembly: the file shows how much legacy boot support still exists in-kernel.
