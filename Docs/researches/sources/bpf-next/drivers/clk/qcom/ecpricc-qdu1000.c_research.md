# Research: sources/bpf-next/drivers/clk/qcom/ecpricc-qdu1000.c

Source group: `group-001129-1a64c8d580c0`
Grouped report: `Docs/researches/groups/group-001129-1a64c8d580c0_research.md`

## `sources/bpf-next/drivers/clk/qcom/ecpricc-qdu1000.c`
- Purpose: Qualcomm ECPRI clock-controller driver for QDU1000. It declares the entire ECPRI clock tree, reset lines, register map layout, and the platform-driver probe path that registers them with the common clock framework.
- Important symbols/configuration: two Lucid Evo alpha PLLs (`ecpri_cc_pll0`, `ecpri_cc_pll1`) are explicitly configured in probe with fixed configs for 700 MHz and 806 MHz; parent routing is encoded through `ecpri_cc_parent_map_{0,1,2}` and matching `clk_parent_data`; rate selection is table-driven through many `freq_tbl` instances for ECPRI core, DMA, fast, ORAN, Ethernet 100G HM/MACSEC, and MSS EMAC paths.
- Clock topology: most leaf clocks are `clk_branch` gates, while Ethernet HM/MACSEC and OCK SRAM clocks use `clk_mem_branch`, which adds memory enable/ack sequencing around the branch gate. Several derived sources are read-only dividers (`clk_regmap_div_ro_ops`), so their divisors come from hardware state rather than software programming.
- Dependencies: relies on Qualcomm clock helpers (`clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap-divider.h`, `common.h`, `reset.h`) and DT clock IDs from `qcom,qdu1000-ecpricc.h`. Parent inputs include DT-provided TCXO and multiple external GCC GPLL outputs, plus the locally defined PLL outputs.
- Integration role: `ecpri_cc_qdu1000_clocks[]` is the ABI-facing export table keyed by DT binding IDs; `ecpri_cc_qdu1000_resets[]` exposes reset control for ECPRI, Ethernet, modem, and NOC blocks; `ecpri_cc_qdu1000_desc` packages clocks, resets, and regmap metadata for `qcom_cc_really_probe()`.
- Risks: this file is heavily table-driven and repetitive, so correctness depends on register offsets, parent-map selector values, and clock-ID indexing all staying aligned with hardware and DT bindings. Reuse of shared freq tables across similarly named blocks reduces duplication but can conceal block-specific mismatches. Many branch-only PHY lane clocks have no explicit parent/rate programming here, so they assume externally driven hardware clocks.
- Study notes: the useful reading path is `PLL config -> parent maps -> RCG source -> divider -> branch/mem branch -> export table`. The distinction between ordinary branch clocks and `clk_mem_branch` is central to understanding which consumers require SRAM/FF memory handshakes in addition to clock gating.
