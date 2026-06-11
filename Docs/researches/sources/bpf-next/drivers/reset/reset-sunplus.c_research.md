# Research: sources/bpf-next/drivers/reset/reset-sunplus.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/reset-sunplus.c`
- Purpose: Sunplus SP7021 reset controller for hiword-mask registers, plus restart handler wired through reset ID 0.
- Key symbols: `sp_resets[]` maps logical reset IDs to packed register/bit positions; `sp_reset_update()` writes `(1 << (16+shift)) | (assert << shift)` to use hardware write-mask semantics; `sp_restart()` pulses reset 0 during system restart.
- Dependencies/integration: derives `nr_resets` from MMIO resource size and 16 bits per hiword-mask register, registers both reset controller and `SYS_OFF_MODE_RESTART` handler.
- Risks/study notes: `sp_resets[]` is sparse hardware knowledge encoded as data; if resource-derived `nr_resets` exceeds table length, logic would be unsafe, so valid DTS/resource sizing matters.
