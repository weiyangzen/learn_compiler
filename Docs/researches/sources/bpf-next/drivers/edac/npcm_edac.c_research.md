# Research: sources/bpf-next/drivers/edac/npcm_edac.c

Source group: `group-001282-56f1614507de`
Grouped report: `Docs/researches/groups/group-001282-56f1614507de_research.md`

## `sources/bpf-next/drivers/edac/npcm_edac.c`
- Purpose: Nuvoton NPCM memory-controller EDAC driver for NPCM7xx and NPCM8xx, handling ECC interrupts and optional debugfs-based error injection.
- Important symbols/config:
  - `struct npcm_platform_data` parameterizes register offsets, masks, and shifts per chip family.
  - `handle_ce()` / `handle_ue()` decode address, data, source ID, syndrome and report via `edac_mc_handle_error()`.
  - `edac_ecc_isr()` checks CE first, then UE, and acknowledges via regmap writes.
  - Debug path: `setup_debugfs()` and `force_ecc_error()` allow syndrome injection on NPCM8xx when `CONFIG_EDAC_DEBUG` is enabled.
  - Probe sets `mtype_cap = MEM_FLAG_DDR4`, `EDAC_FLAG_SECDED`, hardware scrub support, and forces interrupt mode.
- Dependencies: platform/OF matching, `regmap`, EDAC core, debugfs, and polling helper `regmap_read_poll_timeout()`.
- Integration role: one platform driver with per-compatible platform data (`npcm750_edac`, `npcm845_edac`), registering a single `mem_ctl_info`.
- Risks:
  - `npcm_regmap` is a file-global pointer, so concurrent multiple-controller support would be fragile.
  - `edac_remove()` disables ECC (`regmap_update_bits(...ecc_en_mask, 0)`), which is a strong teardown side effect.
  - `edac_ecc_isr()` handles only one of CE/UE per interrupt because of `if/else if`.
- Study notes: the platform-data table is the core abstraction; understanding chip differences mostly means comparing those register definitions.
