# Research: sources/bpf-next/drivers/pinctrl/actions/pinctrl-s900.c

Source group: `group-002992-6449563e0c7f`
Grouped report: `Docs/researches/groups/group-002992-6449563e0c7f_research.md`

## `sources/bpf-next/drivers/pinctrl/actions/pinctrl-s900.c`
Purpose: S900 SoC specialization for the OWL core with the richest feature set in this subset: more GPIO ports, two NAND banks, two CSI blocks, extra I2C/UART variants, and both drive-strength and slew-rate group support.

Important symbols/configuration: besides `MFCTL*`, `PAD_PULLCTL*`, `PAD_ST*`, and `PAD_DRV*`, this file adds `PAD_SR0..2` and uses `SR_PG(...)` entries in `s900_groups[]`. `enum s900_pinmux_functions` is much broader, including `ERAM`, `GPU`, `USB20`, `USB30`, `MIPI_CSI0/1`, `MIPI_DSI`, `NAND0/1`, and auxiliary SIRQ selectors. `s900_padinfo[]` is more expressive because pull encoding supports `HIZ`, `DOWN`, `UP`, and `HOLD`. `s900_gpio_ports[]` defines six ports with irregular widths and offsets. `s900_pad_pinconf_arg2val()` / `_val2arg()` are the only visible callbacks here that support all four generic bias modes plus schmitt.

Dependencies: same OWL core. OF compatible is `"actions,s900-pinctrl"`.

Integration role: this is the most complete exercise of the generic core: mux groups, drive-strength groups, slew-rate groups, richer pull semantics, and a more irregular GPIO layout.

Risks: string group lists again include names not defined in visible `s900_groups[]`, e.g. `eth_smi_dummy`, `uart2_dummy`, `uart3_dummy`, `i2s0_dummy`, `pcm1_dummy`, `mipi_dsi_dummy`, `nand0_dummy`, `nand1_dummy`, plus a few probable typos like `"uart0_tx_mfp_pads"` and `"uart4_rx_tx_mfp_pads"` where group names elsewhere are without `_pads`. Because `s900_groups[]` interleaves mux, drive, and slew groups in one array, downstream pinconf calls depend on selecting the correct group type. Port definitions are nonuniform (`B`/`C`/`D`/`E` interrupt offsets differ substantially), so GPIO/IRQ bugs would be table-driven, not algorithmic.

Study notes: this file shows the full expressive envelope of the OWL framework. If studying the design, start from `s900_pinctrl_data`, then inspect how pull encodings differ from S500/S700, then inspect how `SR_PG` extends group-based pin configuration.
