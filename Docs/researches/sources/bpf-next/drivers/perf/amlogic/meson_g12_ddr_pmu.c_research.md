# Research: sources/bpf-next/drivers/perf/amlogic/meson_g12_ddr_pmu.c

Source group: `group-002967-448983bcad4c`
Grouped report: `Docs/researches/groups/group-002967-448983bcad4c_research.md`

## `sources/bpf-next/drivers/perf/amlogic/meson_g12_ddr_pmu.c`
Purpose: G12/G12B/SM1 hardware backend for the Amlogic DDR PMU core.

Important symbols/configuration: defines G12 monitor register offsets, PMU format attributes for AXI-port selectors (`config1` bits), timer/IRQ behavior, and three `dmc_hw_info` instances (`g12a_dmc_info`, `g12b_dmc_info`, `sm1_dmc_info`) with different `capability` bitmasks. Core hooks are `dmc_g12_counter_enable/disable`, `dmc_g12_set_axi_filter`, `dmc_g12_get_counters`, and `dmc_g12_irq_handler`; `dmc_g12_get_freq_quick()` derives DDR clock from PLL registers to program a 100ms timer window.

Dependencies: the generic core via `meson_ddr_pmu_create/remove()`, platform OF matching, MMIO access, and `meson_ddr_pmu.h`.

Integration role: supplies the SoC-specific register programming and DT match data for the generic DDR PMU core.

Risks: frequency calculation is quick-and-dirty and depends on PLL register interpretation; `dmc_g12_set_axi_filter()` checks `channel > chann_nr`, which permits `channel == chann_nr` and may be off by one if callers ever pass that value; typoed function name `dmc_g12_config_fiter` is harmless but signals low polish.

Study notes: the `capability` bitmasks directly drive format-attribute visibility in the core, so these constants effectively define the user-visible AXI source matrix per SoC.
