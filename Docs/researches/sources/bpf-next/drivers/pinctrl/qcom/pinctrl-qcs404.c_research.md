# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-qcs404.c

Source group: `group-003029-0926ad7f34a0`
Grouped report: `Docs/researches/groups/group-003029-0926ad7f34a0_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-qcs404.c`
- Purpose: `qcs404` TLMM driver with tile-aware pin banks (`north`, `south`, `east`) and a broad mux matrix spanning BLSP, RGB/LCD, HDMI, RGMII, audio, and debug pins.
- Important symbols/config: `qcs404_tiles[]` plus `.tile` in `PINGROUP()`/`SDC_QDSD_PINGROUP()` identify the hardware sub-bank for each pin. The GPIO register layout uses `0x1000 * id` addressing and `intr_target_kpss_val = 4`. Dedicated SDC pins live on the `SOUTH` tile.
- Data model: `qcs404_pins` exposes GPIO `0..119` plus SDC pins `120..126`; `ngpios = 120`. `qcs404_functions[]` is extensive; `qcs404_groups[]` uses indexed initializers and dummy rows to keep group indices aligned with pin IDs.
- Dependencies/integration: shared `pinctrl-msm.h`, standard `msm_pinctrl_probe()`, DT compatible `qcom,qcs404-pinctrl`, and `.tiles/.ntiles` in `qcs404_pinctrl` so the core can understand bank partitioning.
- ABI/integration role: tile names, pin names, function group names, and fixed SDC offsets (`0xc2000`, `0xc3000`) are part of the effective DT/kernel interface. There is no visible wakeirq map here, unlike some other Qualcomm files.
- Risks/study notes: several visible group arrays contain repeated pin names (`gpio_groups[]`, `i2s_1_groups[]`, `i2s_4_groups[]`), which may be intentional aliasing but are worth validating when debugging mux exposure. Because multiple subsystems share the same pins, the indexed `qcs404_groups[]` table is the best single source for conflict analysis.
