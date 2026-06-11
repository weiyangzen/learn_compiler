# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm6115.c

Source group: `group-003032-76ebea2cb16c`
Grouped report: `Docs/researches/groups/group-003032-76ebea2cb16c_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm6115.c`
- Purpose: SM6115 TLMM description split across three register “tiles” (`south`, `east`, `west`), with GPIOs, a special `UFS_RESET`, two SDC buses, and an MPM wakeirq map.
- Important symbols/configuration: `sm6115_tiles` and the tile enum feed the `tile` field in `PINGROUP` and `SDC_QDSD_PINGROUP`; `sm6115_groups` is dense and index-aligned; `sm6115_mpm_map` maps GPIOs to MPM wake interrupts; `sm6115_tlmm` sets `ngpios = 114`, which includes `UFS_RESET`.
- Dependencies/integration: depends on `pinctrl-msm.h` and the common Qualcomm probe path; board integration depends on both the OF compatible `qcom,sm6115-tlmm` and the tile-aware common code understanding the `tiles` metadata.
- Risks: tile selection is additional failure surface beyond register offsets; special pins use different base offsets (`0x78000`, `0x75000`, `0x73000`) and different tiles, so copy/paste errors can misaddress an entire non-GPIO block; function overlap is especially dense around camera, QUP, debug, and nav pins.
- Study notes: `ngpios` counting includes `UFS_RESET`; the standalone `*_groups[]` arrays show logical function reachability, but the `PINGROUP(id, TILE, ...)` rows are what actually bind those functions to mux slot order and register space.
