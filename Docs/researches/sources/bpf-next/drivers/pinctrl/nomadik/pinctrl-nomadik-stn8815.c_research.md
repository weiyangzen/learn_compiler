# Research: sources/bpf-next/drivers/pinctrl/nomadik/pinctrl-nomadik-stn8815.c

Source group: `group-003014-f748f94f3aab`
Grouped report: `Docs/researches/groups/group-003014-f748f94f3aab_research.md`

## `sources/bpf-next/drivers/pinctrl/nomadik/pinctrl-nomadik-stn8815.c`
- STN8815 SoC data file for the same Nomadik core, but much smaller than DB8500. It declares the chip’s usable pins, a limited group set, function mappings, and exports them through `nmk_stn8815_soc`.
- Core data structures are `nmk_stn8815_pins[]`, `nmk_stn8815_groups[]`, `nmk_stn8815_functions[]`, and `nmk_pinctrl_stn8815_init()`. There is no PRCM Alternate-Cx table here.
- The modeled functions are narrow and board-facing: `u0`, `u1`, `mmcsd`, `i2c0`, `i2c1`, `i2cusb`, `clcd`, and `usb`. The file also explicitly records that GPIOs `124-127` are not routed to package pins.
- Integration role is straightforward: the common `pinctrl-nomadik.c` probe chooses this SoC block for compatible `"stericsson,stn8815-pinctrl"`, then all mux/group queries are served from these arrays.
- Dependencies are the same Nomadik pinctrl/GPIO macros as the DB8500 file, but this SoC only relies on basic ALT A/B/C muxing.
- Risks and study notes: naming/comments are less systematic than DB8500 (`mmcsd_b_1_pins` is declared in the “Altfunction A” region, and `usbhs_c_1_pins` sits under the B section), which is harmless to the compiler but makes audit harder. As with DB8500, all mux coverage is static manual data, so drift versus datasheet or DT bindings is the main maintenance risk.
