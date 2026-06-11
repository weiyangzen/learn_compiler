# Research: sources/bpf-next/drivers/md/md-linear.c

Source group: `group-002093-c94e980112c2`
Grouped report: `Docs/researches/groups/group-002093-c94e980112c2_research.md`

## `sources/bpf-next/drivers/md/md-linear.c`
- Purpose: MD “linear” personality. It concatenates member devices into one logical address space, with no redundancy.
- Important symbols:
  - `struct dev_info` and `struct linear_conf`: map ordered member devices to cumulative `end_sector` boundaries.
  - `which_dev()`: binary search from logical sector to backing device.
  - `linear_conf()`: validates layout, computes boundaries, and sets queue limits.
  - `linear_make_request()`: remaps/splits bios and submits them to the correct `rdev`.
  - `linear_add()`: hot-add path that replaces `mddev->private` under RCU.
- Dependencies:
  - MD core from `md.h`, block/bio APIs, queue limit helpers, integrity registration.
- Integration role:
  - Registers the `ID_LINEAR` MD personality.
  - Rejects bitmap usage via `md_check_no_bitmap()`.
  - Supplies size, status, request mapping, hot-add, and error handling hooks.
- Risks:
  - A single broken member breaks the whole array; `linear_error()` marks the array broken.
  - Cross-device bios must be split correctly in `linear_make_request()`.
  - `linear_conf()` mutates `rdev->sectors` when `chunk_sectors` rounding is enabled; that is important state, not just a local calculation.
  - No generic reshape support beyond append-style hot-add.
- Study notes:
  - The core behavior is simple: map by cumulative end sectors, then subtract per-device base and add `data_offset`.
  - The RCU swap in `linear_add()` is there to avoid readers racing with configuration replacement.
