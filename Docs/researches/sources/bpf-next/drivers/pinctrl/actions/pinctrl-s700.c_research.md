# Research: sources/bpf-next/drivers/pinctrl/actions/pinctrl-s700.c

Source group: `group-002992-6449563e0c7f`
Grouped report: `Docs/researches/groups/group-002992-6449563e0c7f_research.md`

## `sources/bpf-next/drivers/pinctrl/actions/pinctrl-s700.c`
Purpose: S700 SoC specialization for the OWL core, extending the same pattern as S500 with a larger Ethernet/I/O matrix and additional mux modes such as Bluetooth.

Important symbols/configuration: `s700_pads[]`, `enum s700_pinmux_functions`, `s700_groups[]`, `s700_functions[]`, `s700_padinfo[]`, `s700_gpio_ports[]`, and `s700_pinctrl_data` are the key data blocks. New function space includes `S700_MUX_BT`, explicit `SIRQ0/1/2`, and `I2C2`. Port E has 8 GPIOs rather than 4. Pinconf translation functions again map generic pull/schmitt settings into small hardware enums.

Dependencies: same OWL core contract as S500. OF match string is `"actions,s700-pinctrl"`.

Integration role: SoC descriptor only; probe delegates directly to `owl_pinctrl_probe()`. Compared with S500, it exercises more of the common code’s flexibility: more GPIOs, more mux alternatives, and broader function-group cross-linking.

Risks: several function group arrays contain names not defined as visible `s700_groups[]` entries in this file, such as `eth_smi_dummy`, `uart2_dummy`, `uart3_dummy`, `i2c1_dummy`, `dsi_dummy`, `nand_dummy`, and odd names like `mfp1_16_14_mfp`; the resolution mechanism is not visible here, so these strings are a review hotspot. Some comments and function names still say `eth_rmii` while enum values use `RGMII/SGMII`, which can obscure hardware intent. As in S500, many groups share bitfields, so order in each `*_mfp_funcs[]` array is semantically significant.

Study notes: compare this file directly against `pinctrl-s500.c` to see how the same macro framework scales. The main things to track are changed GPIO numbering, extra mux functions, and the appearance of string-only “dummy” group references.
