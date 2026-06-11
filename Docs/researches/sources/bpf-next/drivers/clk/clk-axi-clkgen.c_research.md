# Research: sources/bpf-next/drivers/clk/clk-axi-clkgen.c

Source group: `group-001094-1135f0e3bc6f`
Grouped report: `Docs/researches/groups/group-001094-1135f0e3bc6f_research.md`

## `sources/bpf-next/drivers/clk/clk-axi-clkgen.c`
- Purpose: Analog Devices AXI clock generator driver for MMCM-based programmable clocks, including rate search, DRP register access, and optional parent muxing.
- Important symbols/configuration: MMCM register constants, `struct axi_clkgen_limits`, parameter search in `axi_clkgen_calc_params()`, divider encoding in `axi_clkgen_calc_clk_params()`, DRP access helpers (`axi_clkgen_mmcm_read/write`), `axi_clkgen_set_rate()`, and FPGA-family/speed-based limit detection in `axi_clkgen_setup_limits()`.
- Dependencies: ADI AXI common registers/macros, CCF, platform/OF APIs, MMIO, module framework.
- Integration role: wraps an AXI pcore as a single programmable CCF clock with up to two real clock parents plus optional AXI bus clock. It also introspects FPGA technology/speed to select safe VCO/PFD limits.
- Risks: parameter search is brute-force and hardware-limit sensitive; MMCM writes assume DRP busy polling is sufficient and do not explicitly re-enable after rate changes beyond reset control; parent-count handling includes legacy DT compatibility paths that can be misconfigured.
- Study notes: focus on three layers: rate search, MMCM register encoding, and probe-time capability detection. Fractional mode is handled by shifting search precision (`fract_shift`).
