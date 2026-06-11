# Research: sources/bpf-next/drivers/mtd/ubi/kapi.c

Source group: `group-002350-de5cace01113`
Grouped report: `Docs/researches/groups/group-002350-de5cace01113_research.md`

## `sources/bpf-next/drivers/mtd/ubi/kapi.c`
- Purpose: exported kernel-facing UBI API for querying devices/volumes, opening/closing volumes, LEB I/O/mapping operations, syncing, and volume notification registration.
- Important symbols/configuration: `ubi_get_device_info()`, `ubi_get_volume_info()`, `ubi_open_volume*()`, `ubi_close_volume()`, `ubi_leb_read()`, `ubi_leb_write()`, `ubi_leb_change()`, `ubi_leb_erase()`, `ubi_leb_unmap()`, `ubi_leb_map()`, `ubi_is_mapped()`, `ubi_sync()`, notifier APIs around `ubi_notifiers`. Open modes include `UBI_READONLY`, `UBI_READWRITE`, `UBI_EXCLUSIVE`, `UBI_METAONLY`.
- Dependencies: device lifetime through `ubi_get_device()` / `ubi_put_device()`, volume table state in `ubi->volumes`, data-plane work delegated to EBA (`ubi_eba_read_leb*`, `ubi_eba_write_leb`, `ubi_eba_atomic_leb_change`, `ubi_eba_unmap_leb`), volume checking via `ubi_check_volume()`, Linux notifier and VFS APIs.
- Integration role: this is the stable in-kernel front door. Other subsystems should use these wrappers instead of touching UBI internals. It enforces open-mode semantics and initial static-volume verification before exposing volumes.
- Risks: concurrency is delicate around `volumes_lock`, module references, and `vol->ref_count`. `ubi_open_volume_nm()` performs a name lookup under the lock, then re-enters `ubi_open_volume()`, so race handling depends on the second open path. `UBI_METAONLY` has weaker exclusion than full exclusive mode and only blocks exclusive/metaonly, not readers/writers in the same way as other modes.
- Study notes: `leb_read_sanity_check()` is the common policy gate for read APIs. Static-volume reads can mark `vol->corrupted` on ECC/data-integrity errors, but dynamic volumes leave integrity largely to callers.
