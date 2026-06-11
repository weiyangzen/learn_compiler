# Research: sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear1340.c

Source group: `group-003059-502c3b2678d1`
Grouped report: `Docs/researches/groups/group-003059-502c3b2678d1_research.md`

## `sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear1340.c`
- Purpose: SPEAr1340 pinmux driver with a more complex two-level mux model: first select GPIO vs peripheral (`PAD_FUNCTION_EN_*`), then select primary vs alternate peripheral (`PAD_SHARED_IP_EN_*`), plus side registers for GMAC, MCIF, SPDIF, and PCIe/SATA.
- Important symbols/config: `pads_as_gpio_*` resets first-level mux state; `PAD_SHARED_IP_EN_1/2` controls shared-function arbitration (`KBD_ROW_COL_MASK`, `CAM*`, `MCIF_MASK`, `ARM_TRACE_MASK`, `MIPHY_DBG_MASK`); `GMAC_CLK_CFG` selects GMII/RGMII/RMII/SGMII; `PERIP_CFG` chooses MCIF backend and SPDIF/I2S options.
- Dependencies/integration: Uses `pinctrl-spear.h` data structures and `spear_pinctrl_probe()`, matched by `st,spear1340-pinmux`. Unlike spear1310, it provides `gpio_request_endisable()` in machdata instead of a static GPIO pingroup table, so GPIO handoff is computed dynamically from pin number.
- Risks/study notes: `gpio_request_endisable()` computes register spacing with `sizeof(int *)`; these hardware registers are defined at 4-byte offsets, so pointer-size arithmetic is a visible portability risk. `pads_as_gpio_pingroup` clears all first-level mux registers but advertises only four pins, so treat it as a global state-reset helper rather than a normal pad group. Much of the file’s behavior comes from shared-IP conflicts, so read `PAD_SHARED_IP_EN_*` together with the function group using it.
