# Research: sources/bpf-next/drivers/edac/pasemi_edac.c

Source group: `group-001282-56f1614507de`
Grouped report: `Docs/researches/groups/group-001282-56f1614507de_research.md`

## `sources/bpf-next/drivers/edac/pasemi_edac.c`
- Purpose: PCI-based EDAC driver for PA Semi PWRficient on-chip memory controllers.
- Important symbols/config:
  - Register definitions cover controller enable, ECC control, scrub, error status/log, and rank configuration.
  - `pasemi_edac_get_error_info()` reads/acks status and clears SBE overflow.
  - `pasemi_edac_process_error_info()` maps hardware status to EDAC corrected/uncorrected events using `MCDEBUG_ERRLOG1A` chip-select info.
  - `pasemi_edac_init_csrows()` derives per-rank DIMM size from `MCDRAM_RANKCFG`.
  - Probe enables relevant logging/detection bits, builds two EDAC layers (chip-select and channel), sets scrub capabilities, clears stale status, then registers the controller.
- Dependencies: PCI config-space access, EDAC MC core, global `edac_op_state` via `opstate_init()`.
- Integration role: classic PCI EDAC memory-controller driver keyed by vendor/device ID.
- Risks:
  - `last_page_in_mmc` and `system_mmc_id` are global across devices and accumulate state.
  - Error reporting uses `mci->csrows[cs]`, reflecting older EDAC internals and making assumptions about valid `cs`.
  - Probe sets up controller policy bits but does not restore them on remove.
- Study notes: this driver is compact; the main logic is “read status -> decode chip-select -> report EDAC event”.
