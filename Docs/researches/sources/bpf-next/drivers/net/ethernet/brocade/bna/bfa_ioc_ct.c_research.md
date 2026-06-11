# Research: sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_ioc_ct.c

Source group: `group-002420-2873071dbebe`
Grouped report: `Docs/researches/groups/group-002420-2873071dbebe_research.md`

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_ioc_ct.c`
- Purpose: ASIC-specific IOC backend for CT and CT2 chips. It fills `struct bfa_ioc_hwif` vtables (`nw_hwif_ct`, `nw_hwif_ct2`) and implements BAR/register setup, firmware ownership, fail-sync, port mapping, interrupt mode, and PLL/memory bring-up.
- Important symbols: `bfa_ioc_ct_firmware_lock/unlock()` manage firmware use-count with hardware semaphores and reject mixed FW versions; `bfa_ioc_ct_reg_init()` / `bfa_ioc_ct2_reg_init()` populate `ioc->ioc_regs`; `bfa_ioc_ct_sync_*()` use `ioc_fail_sync` split into ack/req bitfields; `bfa_ioc_ct_pll_init()` and `bfa_ioc_ct2_pll_init()` perform low-level reset/PLL/NFC/MBIST sequences.
- Dependencies/integration: depends on `bfi.h` for IOC states and ASIC modes, and `bfi_reg.h` for raw register offsets/bitfields. Exported setters `bfa_nw_ioc_set_ct_hwif()` / `bfa_nw_ioc_set_ct2_hwif()` plug this file into generic IOC code.
- Risks: extensive hard-coded register sequencing and magic values, multiple `BUG_ON()` paths on inconsistent hardware state, and timing-sensitive `udelay()`/poll loops. Sync logic is subtle: stale per-function fail bits can trigger full IOC state reset.
