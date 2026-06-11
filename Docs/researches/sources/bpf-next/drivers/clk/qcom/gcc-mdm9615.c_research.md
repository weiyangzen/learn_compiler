# Research: sources/bpf-next/drivers/clk/qcom/gcc-mdm9615.c

Source group: `group-001135-fd89f5b754e1`
Grouped report: `Docs/researches/groups/group-001135-fd89f5b754e1_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-mdm9615.c`
Implements the GCC driver for `qcom,gcc-mdm9615`, using an older Qualcomm clock style. The file models PLLs (`pll0`, `pll8`, `pll14`, plus external `pll4_vote`), classic `clk_rcg` generators with explicit `ns/md` and `mn/p/s` bitfield layouts, branch gates, reset lines, and a final `qcom_cc_desc` for probe/registration.

Important visible structure:
- DT input parents are minimal: `DT_CXO` and `DT_PLL4`; most other roots are local PLLs or vote wrappers.
- Parent maps distinguish `CXO+PLL8` and `CXO+PLL14` muxes; UART/QUP/SDC/USB clocks all reuse those maps with per-clock `freq_tbl` entries.
- Peripheral coverage in the visible file includes GSBI UART/QUP blocks, GP clocks, PRNG, SDC1/2, USB HS1/HSIC, CE1, DMA BAM, PMIC arbiter, ADM0, RPM message RAM, and EBI2.
- Exports are assembled in `gcc_mdm9615_clks[]` and `gcc_mdm9615_resets[]`, keyed by two dt-binding headers: clocks and resets.
- Probe is straightforward: `qcom_cc_map()` followed by `qcom_cc_really_probe()`.

Dependencies and integration role:
- Depends on older Qualcomm clock helpers (`clk_pll.h`, `clk_rcg.h`, `clk_branch.h`, `reset.h`) and both dt-binding headers.
- Acts as the SoC-specific description layer translating register layout and mux/divider encoding into common clock framework objects.

Risks and study notes:
- This file uses the older `clk_rcg` API, so field definitions (`mn`, `p`, `s`) are hand-described per clock; bitfield mistakes are a bigger risk than in newer `clk_rcg2`-based drivers.
- Several clocks mix `CLK_SET_PARENT_GATE`, `CLK_SET_RATE_GATE`, and `CLK_SET_RATE_PARENT`; those policy choices affect safe reparenting/rate changes and are worth tracing when debugging runtime clock changes.
- `pll4_vote` is modeled as an external DT parent rather than an in-file PLL, so board/DT correctness matters directly for any consumer using that path.
- Good study path: inspect one family such as GSBI1. The source RCG, branch gate, halt bit, and reset entry show the standard pattern repeated across the rest of the older MDM9615 driver.
