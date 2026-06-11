# Research: sources/bpf-next/drivers/mtd/chips/fwh_lock.h

Source group: `group-002330-dc9b4690bae6`
Grouped report: `Docs/researches/groups/group-002330-dc9b4690bae6_research.md`

## `sources/bpf-next/drivers/mtd/chips/fwh_lock.h`
- Purpose: firmware-hub-specific block lock/unlock helper, meant to override normal Intel-style lock callbacks for parts whose lock registers live outside the main flash array.
- Important symbols: `enum fwh_lock_state`, `struct fwh_xxlock_thunk`, `fwh_xxlock_oneblock()`, `fwh_lock_varsize()`, `fwh_unlock_varsize()`, and `fixup_use_fwh_lock()`.
- Dependencies: `cfi_varsize_frob()` for aligned block iteration plus generic `get_chip()/put_chip()` and `CMD()`/`map_write()` helpers from the CFI core.
- Integration role: this header is intended to be included by a command-set driver that can switch `mtd->_lock`/`_unlock` to these FWH handlers via `fixup_use_fwh_lock()`.
- Risks and study notes: comments explicitly say interleaved chips are untested and likely broken; address calculation subtracts `0x400000` from `chip->start`, so the helper refuses chips below that threshold and is tightly coupled to FWH register placement.
