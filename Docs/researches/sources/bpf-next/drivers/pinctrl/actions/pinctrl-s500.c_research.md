# Research: sources/bpf-next/drivers/pinctrl/actions/pinctrl-s500.c

Source group: `group-002992-6449563e0c7f`
Grouped report: `Docs/researches/groups/group-002992-6449563e0c7f_research.md`

## `sources/bpf-next/drivers/pinctrl/actions/pinctrl-s500.c`
Purpose: S500 SoC specialization for the OWL core. It enumerates pads, mux functions, mux groups, drive-strength groups, pad pull/schmitt capabilities, GPIO port layout, and pinconf value translation.

Important symbols/configuration: register offsets `MFCTL*`, `PAD_PULLCTL*`, `PAD_ST*`, `PAD_DRV*` define the local register map. `s500_pads[]` is the full pin namespace. `enum s500_pinmux_functions` and `s500_functions[]` define logical functions exported to pinmux. `s500_groups[]` mixes `MUX_PG` and `DRV_PG` entries. `s500_padinfo[]` declares which pads support pull and/or schmitt settings. `s500_gpio_ports[]` maps port MMIO layouts. `s500_pad_pinconf_arg2val()` and `_val2arg()` translate Linux generic pull/schmitt configs to hardware values. `s500_pinctrl_data` is the single SoC descriptor passed to `owl_pinctrl_probe()`.

Dependencies: built on `pinctrl-owl.h` macros and `owl_pinctrl_probe()`. Linux-visible compatible string is `"actions,s500-pinctrl"` via the OF match table.

Integration role: pure data/configuration layer for the generic OWL engine; it defines how S500 hardware registers are interpreted.

Risks: many groups intentionally share identical bitfields (`rmii_txd0_mfp` and `rmii_txd1_mfp`, `ks_in*`, etc.), so group/function ordering must exactly match hardware encoding. Some mux function enum entries are commented out (`I2C2`, `SIRQ*`) while pads still exist, so feature exposure is intentionally incomplete. `PAD_PULLCTL_CONF(DNAND_D0..D7, 2, 2, 1)` maps eight data pins to the same pull field, which is hardware-driven but easy to misread during maintenance.

Study notes: this file is a good baseline because it is table-heavy but comparatively regular: no slew-rate groups, no dummy function-group strings, and simple pull encoding (`down`/`up` only).
