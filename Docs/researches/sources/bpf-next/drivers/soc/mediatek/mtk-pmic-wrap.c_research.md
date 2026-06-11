# Research: sources/bpf-next/drivers/soc/mediatek/mtk-pmic-wrap.c

Source group: `group-003289-147066e38e74`
Grouped report: `Docs/researches/groups/group-003289-147066e38e74_research.md`

## `sources/bpf-next/drivers/soc/mediatek/mtk-pmic-wrap.c`
Purpose: full PMIC wrapper bus driver, including SoC register maps, PMIC DEW register maps, SPI/dual-IO/security init, interrupt handling, and regmap export.

Important symbols/config:
- Two major data layers: `pmic_wrapper_type` for wrapper-controller capabilities/registers and `pwrap_slv_type` for PMIC-side DEW layout and bus ops.
- Read/write paths support 16-bit and 32-bit PMIC protocols through `pwrap_slv_regops`.
- Initialization pipeline: reset wrapper/slave, enable wrapper, configure clocks/timings, optional SIDLY tuning, dual-IO, cipher/CRC security, SoC-specific extras, then mark init-done.
- Large OF match tables connect wrapper compatibles and child PMIC compatibles to the proper tables.

Dependencies/integration:
- Platform driver with clocks, resets, IRQ, child population, and dynamically created regmap for the PMIC bus.
- Child node matching under the wrapper DT node determines the PMIC-side behavior.

Risks/study notes:
- This file is table-heavy and hardware-stateful; most bugs here are SoC/PMIC combination specific.
- Some constants are flagged `/* NEED CONFIRM */` for `mt8195` wrapper interrupt/arbitration masks, so MT8195 support may still rely on unverified values.
- Bootloader-initialized wrappers skip most init if `PWRAP_INIT_DONE2` is already set; debugging must account for firmware-established state.
