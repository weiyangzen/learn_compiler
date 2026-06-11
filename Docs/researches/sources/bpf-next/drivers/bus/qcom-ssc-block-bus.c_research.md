# Research: sources/bpf-next/drivers/bus/qcom-ssc-block-bus.c

Source group: `group-001079-cd48924e997c`
Grouped report: `Docs/researches/groups/group-001079-cd48924e997c_research.md`

## `sources/bpf-next/drivers/bus/qcom-ssc-block-bus.c`
- Purpose: Qualcomm SSC block bring-up shim that sequences clocks, resets, AXI-halt state, clamp overrides, power domains, and child population so an SSC block becomes accessible over AHB.
- Important symbols: `struct qcom_ssc_block_bus_data`, `qcom_ssc_block_bus_init()/deinit()`, power-domain helpers, `qcom_ssc_block_bus_probe()`, and `qcom,halt-regs` parsing.
- Dependencies/integration: uses syscon/regmap for halt registers, six named clocks, two resets, two power domains (`ssc_cx`, `ssc_mx`), two override MMIO resources, and OF child population.
- Risks/study notes: probe ignores the return value of `qcom_ssc_block_bus_init()` and `of_platform_populate()`; many failure/unwind paths use `clk_disable()` after `clk_prepare_enable()`, which is not the symmetric API; there is no child depopulation or controller-specific remove rollback beyond raw deinit and PD detach.
