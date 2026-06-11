# Research: sources/bpf-next/sound/pci/ice1712/quartet.c

Source group: `group-004249-21d7d16a84fb`
Grouped report: `Docs/researches/groups/group-004249-21d7d16a84fb_research.md`

## `sources/bpf-next/sound/pci/ice1712/quartet.c`
- Board support for Infrasonic Quartet. It manages three layers of external logic: AK4113 over I2C for S/PDIF input, AK4620 codec chips over a GPIO SPI-like transport, and CPLD/external registers over GPIO for clocking, routing, mute, phantom power, and monitor paths.
- Important symbols are `struct qtet_spec` caching `scr`, `mcr`, and `cpld`; the GPIO bit definitions for external registers; clock conversion tables `qtet_rates[]` / `cks_vals[]`; register writers `set_scr()`, `set_mcr()`, `set_cpld()`; AK4620 rate handling in `qtet_akm_set_rate_val()`; and the custom clock-source API (`qtet_is_spdif_master`, `qtet_set_rate`, `qtet_set_spdif_clock`, `qtet_get_spdif_master_type`).
- Integration is deep: `qtet_init()` overrides the generic rate model, publishes three external clock names, reuses `ice->pro_open` and `ice->spdif.ops.open` to clamp runtime rate during external S/PDIF sync, builds AKM controls plus board-specific controls, and exposes a proc entry showing binary register snapshots.
- Risks/study notes: nearly every feature depends on carefully ordered GPIO toggling with fixed delays, so the cached register model in `qtet_spec` is critical; external clock behavior has three distinct modes (SPDIF, word clock 1xFS, word clock 256xFS); and hardware state changes are often multi-step to protect relays or phantom power sequencing. This file is the most custom clock/routing implementation in the set.
