# Research: sources/bpf-next/drivers/mtd/chips/cfi_cmdset_0020.c

Source group: `group-002330-dc9b4690bae6`
Grouped report: `Docs/researches/groups/group-002330-dc9b4690bae6_research.md`

## `sources/bpf-next/drivers/mtd/chips/cfi_cmdset_0020.c`
- Purpose: MTD chip driver for CFI command set `0x0020` (ST Advanced Architecture), implementing NOR read/write/erase/lock/unlock/suspend/resume on top of `map_info`/`cfi_private`.
- Important symbols: `cfi_cmdset_0020()` reads the ST extended query table and seeds per-chip timing defaults; `cfi_staa_setup()` builds `mtd_info` and erase-region geometry; core per-operation helpers are `do_read_onechip()`, `do_write_buffer()`, `do_erase_oneblock()`, `do_lock_oneblock()`, and `do_unlock_oneblock()`.
- Dependencies: heavy use of `linux/mtd/cfi.h` geometry helpers/macros (`CMD`, `cfi_interleave`, `map_word_*`, `cfi_read_pri`), `flchip` state machine fields, waitqueues, mutexes, and MTD core callbacks.
- Integration role: this is the command-set backend selected by generic probe code when `P_ID_ST_ADV` is discovered; it attaches itself to `map->fldrv`, exports `cfi_cmdset_0020`, and fills `mtd_info` ops for higher MTD layers.
- Risks and study notes: state transitions are subtle and polling-based, especially erase-suspend during reads; `cfi_staa_unlock()` only unlocks one block and ignores `len`, unlike `cfi_staa_lock()`; `cfi_staa_writev()`’s final short flush checks `thislen != ECCBUF_SIZE` even though it writes `buflen`, which looks inconsistent; `cfi_staa_destroy()` frees `cfi` and `cmdset_priv` but not `mtd->eraseregions`, so the region array’s lifetime is worth tracing.
