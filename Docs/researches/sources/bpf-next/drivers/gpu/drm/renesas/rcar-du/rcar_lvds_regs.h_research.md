# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_lvds_regs.h

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_lvds_regs.h`
- Purpose: register definitions for the R-Car LVDS block, spanning Gen2/Gen3 and D3/E3-only extended PLL and stripe logic.
- Important symbols: `LVDCR0/1` for mode/power/channel control, `LVDPLLCR` with several generation-specific field interpretations, `LVDCTRCR` and `LVDCHCR` for signal/lane routing, and D3/E3-only `LVDSTRIPE`, `LVDSCR`, `LVDDIV`.
- Dependencies/configuration: assumes users know which fields apply to which generation; many bit names are overloaded (`PWD` vs `BEN`).
- Integration role: low-level MMIO vocabulary consumed by `rcar_lvds.c`.
- Risks: same register offsets expose incompatible semantics across variants; using the wrong field set is an easy bring-up failure mode.
- Study notes: separate “simple PLL” versus “extended PLL” mentally; the comments already mark the variant boundaries.
