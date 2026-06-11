# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sdx75.c

Source group: `group-003032-76ebea2cb16c`
Grouped report: `Docs/researches/groups/group-003032-76ebea2cb16c_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sdx75.c`
- Purpose: SDX75 TLMM description for a larger pin bank (`GPIO_0..GPIO_132`) plus two SDC buses; it is the most feature-rich of the SDX modem files shown.
- Important symbols/configuration: `PINGROUP` now exposes `egpio_enable` and `egpio_present` bits and allows 11 mux entries instead of 10; `REG_BASE` is `0x100000`; `SDC_QDSD_PINGROUP` handles both `sdc1_*` and `sdc2_*`; `sdx75_pdc_map` is a large wakeirq map; `sdx75_pinctrl` sets `ngpios = 133`.
- Dependencies/integration: uses the same `pinctrl-msm.h` core, but the probe path is slightly newer: `of_device_get_match_data()` fetches the `msm_pinctrl_soc_data` from the OF match table, and probe fails with `-EINVAL` if no match data is present.
- Risks: this file packs many unrelated domains into one table set: Ethernet/RGMII/SGMII, multiple QUP instances, QLINK, QDSS, MI2S, SD card test pins; this increases the chance of copy/paste register or mux-order mistakes; the big wakeirq table is another review hotspot.
- Study notes: SDX75 is a good example of how newer Qualcomm TLMM descriptions evolve: more mux slots, explicit eGPIO fields, more test/debug muxes, and a larger non-GPIO tail (`SDC1_*` and `SDC2_*` groups at indices `133..139`).
