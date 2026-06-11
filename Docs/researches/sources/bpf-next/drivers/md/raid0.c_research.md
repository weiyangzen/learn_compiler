# Research: sources/bpf-next/drivers/md/raid0.c

Source group: `group-002095-6c1f7d4a716a`
Grouped report: `Docs/researches/groups/group-002095-6c1f7d4a716a_research.md`

## `sources/bpf-next/drivers/md/raid0.c`
- Purpose: MD RAID0 personality implementation. It builds striping geometry, maps bios to member devices, handles discard splitting across stripes/zones, supports limited takeover from RAID1/4/5/10, and registers the `raid0` MD submodule.
- Important symbols/configuration: `default_layout` is a module parameter controlling multizone layout fallback; `UNSUPPORTED_MDDEV_FLAGS` is cleared during takeover; `create_strip_zones()` derives `r0conf`, trims each `rdev->sectors` down to chunk alignment, and selects `RAID0_ORIG_LAYOUT` vs `RAID0_ALT_MULTIZONE_LAYOUT`; `find_zone()` resolves logical sectors to strip zones; `map_sector()` performs the core stripe-to-device translation with a power-of-two fast path; `raid0_make_request()` splits bios at chunk boundaries before remap/submission.
- Dependencies: relies on MD core types/helpers from `md.h`, striping metadata from `raid0.h`, RAID5 parity layout constant(s) via `raid5.h`, and block-layer bio/queue helpers (`bio_submit_split_bioset`, `queue_limits_set`, `submit_bio_noacct`, discard helpers, integrity registration).
- Integration role: this is the full level-0 personality entrypoint through `raid0_personality`; `raid0_run()` computes geometry and queue limits, `raid0_status()` exposes chunk size, `raid0_error()` marks the array broken on any member failure, and module aliases bind it to MD personality/level identifiers.
- Risks: `create_strip_zones()` mutates visible device sizes in place after chunk rounding; multizone layout compatibility is delicate and depends on persisted `mddev->layout` or module default; `find_zone()` ends in `BUG()` if geometry/accounting is inconsistent; RAID0 has no redundancy, so `raid0_error()` effectively fails the array on a single broken member; discard handling across multizone/original-layout cases is arithmetic-heavy and easy to regress.
- Study notes: the key control flow is `raid0_run()` -> `create_strip_zones()` -> `raid0_make_request()` -> `raid0_map_submit_bio()`. For multizone behavior, compare how `RAID0_ORIG_LAYOUT` uses `bio_sector` plus `disk_shift`, while alternate layout remaps using the zone-relative `sector`.
