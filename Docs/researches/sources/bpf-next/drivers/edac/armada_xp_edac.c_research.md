# Research: sources/bpf-next/drivers/edac/armada_xp_edac.c

Source group: `group-001279-937be9dd1b3f`
Grouped report: `Docs/researches/groups/group-001279-937be9dd1b3f_research.md`

## `sources/bpf-next/drivers/edac/armada_xp_edac.c`
- Purpose and integration: implements two Marvell Armada XP EDAC platform drivers in one module, one `edac_mc` driver for the SDRAM controller (`axp_mc_driver`) and one `edac_device` driver for the Aurora L2 cache (`aurora_l2_driver`); module init rejects registration if GHES already owns EDAC and forces poll mode.
- Important symbols and dependencies: large register map for SDRAM and Aurora blocks; `axp_mc_calc_address()` reconstructs an error address from CS/bank/row/col using bus width and interleaving; `axp_mc_check()` reads/clears counters and cause registers, reports aggregate old errors plus the latest detailed error via `edac_mc_handle_error()`; `axp_mc_read_config()` populates DIMM geometry/type from controller registers; `aurora_l2_check()` decodes source/transaction/error/address/way and reports via `edac_device_handle_ce/ue()`. Depends on OF matching, `cache-l2x0.h`, `cache-aurora-l2.h`, EDAC MC/device core, and optional EDAC debugfs injection.
- Risks and study notes: `axp_mc_calc_address()` has visibly suspicious expressions like `row & 0xffff << 16` while `row` is `uint16_t`, so the non-interleaved row contribution looks effectively zero; `aurora_l2_check()` reports remaining `cnt_ce` errors with `edac_device_handle_ue()` instead of CE; width is post-adjusted for some SoCs (`armada380`, `98dx3236`), so address math depends on both controller config and machine compatibility.
