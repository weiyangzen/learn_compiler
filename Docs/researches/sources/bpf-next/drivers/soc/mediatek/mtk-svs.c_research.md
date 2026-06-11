# Research: sources/bpf-next/drivers/soc/mediatek/mtk-svs.c

Source group: `group-003290-6d674111fde8`
Grouped report: `Docs/researches/groups/group-003290-6d674111fde8_research.md`

## `sources/bpf-next/drivers/soc/mediatek/mtk-svs.c`
- Purpose: MediaTek SVS (Smart Voltage Scaling) platform driver. It calibrates per-bank voltages from efuse/thermal data, programs SVS hardware phases (`INIT01`, `INIT02`, `MON`), and adjusts Linux OPP voltages at runtime.
- Important symbols: `struct svs_platform`, `struct svs_bank`, `struct svs_bank_pdata`; phase/mode enums; register index table `svs_regs_v2`; per-SoC bank tables (`svs_mt8195_banks`, `svs_mt8186_banks`, etc.); voltage helpers like `svs_adjust_pm_opp_volts()`, `svs_set_bank_phase()`, `svs_get_bank_volts_v2/v3()`.
- Dependencies/integration: tightly coupled to `dev_pm_opp`, regulators, runtime PM, thermal zones, NVMEM efuse cells, reset/clock frameworks, IRQ handling, and DT compatibles in `svs_of_match`. Probe path is: SoC-specific `probe()` callback -> efuse reads/parsing -> OPP/bank setup -> IRQ registration -> `svs_start()`.
- Risks: logic is stateful and bank-order dependent; 2-line bank handling updates only part of the OPP table and then resyncs from OPP, so turn-point mistakes propagate. The interrupt-source test in `svs_isr()` is non-obvious because matching `int_st` causes `continue`, so correctness depends on `INTST` semantics not shown here. Error handling falls back to default OPP voltages, which is safe but can mask marginal calibration issues.
- Study notes: MT8183 is materially different: it runs `INIT01`, uses vboot/regulator sequencing, and has custom thermal-efuse parsing. New SoC enablement mainly means adding bank tables, fuse maps, thermal coefficient, and a probe/parsing strategy.
