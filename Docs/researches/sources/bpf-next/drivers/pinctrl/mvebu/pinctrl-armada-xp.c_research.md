# Research: sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-armada-xp.c

Source group: `group-003013-eeaf4aa4ebee`
Grouped report: `Docs/researches/groups/group-003013-eeaf4aa4ebee_research.md`

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-armada-xp.c`
- Purpose: pinctrl support for Armada XP variants and a smaller 98DX32xx/42xx switch family subset, including suspend/resume save-restore of MPP registers.
- Important symbols: `enum armada_xp_variant`, `armada_xp_mpp_modes[]` for MV7823x/60/460, separate `mv98dx3236_mpp_modes[]`, per-variant `mpp_controls`/GPIO-range arrays, global `mpp_saved_regs`, and suspend/resume callbacks.
- Dependencies/config: DT matches `marvell,mv78230-pinctrl`, `marvell,mv78260-pinctrl`, `marvell,mv78460-pinctrl`, `marvell,98dx3236-pinctrl`, `marvell,98dx4251-pinctrl`; final probe is MMIO-backed via `mvebu_pinctrl_simple_mmio_probe()`.
- Integration role: selects one of several SoC descriptions at probe time, computes number of MPP registers from `nmodes`, allocates a suspend buffer, and relies on the MVEBU core for registration and DT mapping.
- Risks: `mpp_saved_regs` and `armada_xp_pinctrl_info` are global mutable state, so multiple devices would share suspend storage and selected variant; the switch handles `V_98DX3336` but no OF match entry exposes it here; suspend/resume assumes `control_data[0].base` is the correct contiguous register bank.
- Study notes: useful example of truncating a larger mode table by setting `soc->nmodes` from `npins` rather than `ARRAY_SIZE()`, and of adding platform-driver PM hooks around the common core.
