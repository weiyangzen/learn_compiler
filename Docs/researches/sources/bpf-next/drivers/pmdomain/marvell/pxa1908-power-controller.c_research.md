# Research: sources/bpf-next/drivers/pmdomain/marvell/pxa1908-power-controller.c

Source group: `group-003096-a10fa23e869e`
Grouped report: `Docs/researches/groups/group-003096-a10fa23e869e_research.md`

## `sources/bpf-next/drivers/pmdomain/marvell/pxa1908-power-controller.c`
Purpose: auxiliary-driver-backed generic PM domain provider for Marvell PXA1908 APMU domains (`vpu`, `gpu`, `gpu2d`, `isp`, `dsi`, `audio`).

Important symbols/configuration: `struct pxa1908_pd[_ctrl/_data]`, `domains[]`, `DOMAIN()` macro, APMU register offsets, per-domain special cases in `pxa1908_pd_is_on()`, `pxa1908_*_power_on/off()`. `keep_on` and `GENPD_FLAG_ALWAYS_ON` are used to keep DSI alive until a real DSI driver exists.

Dependencies: generic PM domains, `regmap`, `syscon_node_to_regmap()`, DT power IDs from `dt-bindings/power/marvell,pxa1908-power.h`, auxiliary bus binding `"clk_pxa1908_apmu.power"`.

Integration role: initializes a onecell genpd provider on the parent OF node, syncing software state with current hardware state at probe and removing/powering down non-persistent domains at remove.

Risks/study notes: static global `domains[]` means driver instances would share mutable state, so it assumes one controller instance. Power-on/off sequencing is mostly raw register writes with short poll windows; timeout handling logs errors but does not attempt recovery. DSI/AUDIO bypass the main status register path, so their semantics differ from the other four domains.
