# Research: sources/bpf-next/drivers/pinctrl/pxa/pinctrl-pxa2xx.c

Source group: `group-003024-102d1a96f76c`
Grouped report: `Docs/researches/groups/group-003024-102d1a96f76c_research.md`

## `sources/bpf-next/drivers/pinctrl/pxa/pinctrl-pxa2xx.c`
- Purpose: shared PXA2xx pinctrl/pinmux/pinconf implementation that turns per-pin declarative descriptions into one-pin groups and global function lists, and programs GAFR/GPDR/PGSR registers.
- Important symbols: `pxa2xx_build_functions()` deduplicates function names across all pins; `pxa2xx_build_groups()` derives per-function group name arrays; `pxa2xx_pmx_set_mux()` finds the pin/function descriptor and writes AF bits plus direction bit; `pxa2xx_pconf_group_get/set()` expose low-power sleep state via PGSR.
- Dependencies: generic pinconf DT mapping/free helpers, local PXA header macros and structs, MMIO register arrays passed from family drivers.
- Integration role: behavioral core for both PXA25x and PXA27x. Treats each pin as its own pinctrl group, so mux selection is effectively “choose function for this pin”.
- Risks: array sizing in `pxa2xx_pinctrl_init()` uses `roundup(maxpin, 16)` and `roundup(maxpin, 32)` as element counts, which seems much larger than needed and conceptually mixes max pin number with register-bank count. Function deduplication is by name only, so same logical function spanning multiple pins becomes one global function with multiple one-pin groups, which is intended but easy to misread.
- Study notes: `df->muxval` packs direction in bit 0 and alternate-function value in upper bits; `pxa2xx_pmx_set_mux()` splits that into GPDR and GAFR writes.
