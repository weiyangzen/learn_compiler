# Research: sources/bpf-next/drivers/mtd/spi-nor/winbond.c

Source group: `group-002348-3405eeec2270`
Grouped report: `Docs/researches/groups/group-002348-3405eeec2270_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/winbond.c`
- Purpose: Winbond-specific SPI-NOR support, including SFDP fixups, multi-die readiness handling, extended-address-register quirks, and OTP wiring.
- Important symbols: `w25q128_post_bfpt_fixups()` corrects clone size misreporting; `w25q256_post_bfpt_fixups()` infers 4-byte opcode support from SFDP revision; `winbond_nor_select_die()` and `winbond_nor_multi_die_ready()` serialize readiness checks per die; `winbond_nor_set_4byte_addr_mode()` clears EAR when leaving 4-byte mode.
- Dependencies: built on generic core helpers for SPI memory ops, status polling, OTP backends, and SFDP fixup plumbing.
- Integration role: `winbond_nor_parts[]` binds particular IDs to fixups/flags/OTP layout, while `winbond_nor_late_init()` installs a vendor `set_4byte_addr_mode` for all Winbond parts to preserve safe exit behavior.
- Risks: several behaviors are inferred from SFDP version or known silicon quirks despite JEDEC ID reuse. Multi-die support derives `n_dice` from total size, so it is tuned to known families rather than a generic discovery mechanism.
- Study notes: this file shows how vendor code compensates for ID aliasing and under-described hardware without changing the generic SPI-NOR core contract.
