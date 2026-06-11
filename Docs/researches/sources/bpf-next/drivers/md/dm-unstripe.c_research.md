# Research: sources/bpf-next/drivers/md/dm-unstripe.c

Source group: `group-002083-15edfacdf5e2`
Grouped report: `Docs/researches/groups/group-002083-15edfacdf5e2_research.md`

## `sources/bpf-next/drivers/md/dm-unstripe.c`
Purpose: simple DM target that maps a linear logical view onto one stripe position of an already-striped underlying device by skipping over the other stripes.

Important symbols/configuration:
- `struct unstripe_c` stores underlying device, stripe geometry, selected stripe index, computed offset/width, and chunk-size shift optimization.
- Target arguments: `<number of stripes> <chunk size> <stripe #> <dev_path> <offset>`.
- `unstripe_ctr()` validates arguments, opens the underlying device, computes `unstripe_offset` and `unstripe_width`, verifies target length is divisible by chunk size, and sets max I/O length to one chunk.
- `map_to_core()` performs the key address translation: convert logical sector to chunk-row index, skip `unstripe_width` sectors per row, and add selected-stripe offset.
- `unstripe_map()` remaps the bio to the underlying device plus `physical_start`.
- `unstripe_io_hints()` sets `limits->chunk_sectors`.

Dependencies:
- DM core target APIs only; no metadata or async machinery.
- Uses `is_power_of_2`, `fls`, `sector_div`, device open/close helpers.

Integration role:
- Registers a standalone `unstriped` target (`module_dm(unstripe)`).
- Acts as a geometry-transform layer for existing striped storage.

Risks:
- Validation allows `uc->unstripe == uc->stripes` when `stripes > 1` because the check is `>` instead of `>=`; the error message suggests the intended valid range is inclusive of 0 and exclusive of stripe count.
- `chunk_shift` optimization is only enabled for power-of-two chunk sizes; otherwise `sector_div` is used on the hot path.
- Correctness assumes the underlying layout really matches the given stripe geometry.

Study notes:
- This file is self-contained; the core to verify is the mapping math in `map_to_core()`.
- Compare constructor argument validation with the emitted table status to understand the external ABI.
