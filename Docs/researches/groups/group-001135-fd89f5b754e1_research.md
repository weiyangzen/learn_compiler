## `sources/bpf-next/drivers/clk/qcom/gcc-kaanapali.c`
Implements the Qualcomm Global Clock Controller driver for the `qcom,kaanapali-gcc` DT compatible. The file is a large static clock topology description: PLL roots (`gcc_gpll0/1/4/7/9` plus `gcc_gpll0_out_even`), parent maps/`clk_parent_data`, many `clk_rcg2` rate generators, `clk_branch` gates, a few PHY mux/divider helpers, GDSCs, reset mappings, and the final `qcom_cc_desc` used by `qcom_cc_probe()`.

Important visible structure:
- Input clock indices (`DT_*`) and logical parent IDs (`P_*`) separate DT-provided sources from internal mux selection values.
- Many subsystems are modeled explicitly: PCIe, UFS PHY, USB3, SDCC, PDM, GP clocks, and several QUPv3 wrapper instances. The pattern is usually `*_clk_src` RCG or mux feeding a `*_clk` branch.
- `gcc_kaanapali_clocks[]`, `gcc_kaanapali_gdscs[]`, and `gcc_kaanapali_resets[]` are the exported ABI surface keyed by dt-binding IDs from `qcom,kaanapali-gcc.h`.
- `gcc_dfs_clocks[]` enables DFS handling for a large set of QUPv3 serial source clocks.
- `clk_kaanapali_regs_configure()` applies one special hardware quirk: `qcom_branch_set_force_mem_core()` for `gcc_ufs_phy_ice_core_clk`.

Dependencies and integration role:
- Depends on the Qualcomm common clock framework helpers in `common.h`, `clk-*.h`, `gdsc.h`, and `reset.h`, plus the dt-binding header for public clock/reset IDs.
- Registers as a platform driver with `subsys_initcall`, exposing clocks/resets/power domains to consumers through the common Qualcomm CC probe path.

Risks and study notes:
- The file is highly table-driven and copy-paste heavy; correctness depends on exact register offsets, halt semantics, parent maps, and binding index alignment.
- There are many repeated frequency tables reused across wrappers; maintenance errors are most likely to appear as wrong `cmd_rcgr` offsets or mismatched source/branch pairing.
- `gcc_kaanapali_critical_cbcrs[]` contains two entries at `0x52010` with different comments, worth checking against hardware docs if debugging critical-clock bring-up.
- Good study path: follow one domain end-to-end, e.g. `gcc_usb30_prim_master_clk_src` -> `gcc_usb30_prim_master_clk` -> `gcc_kaanapali_clocks[]`, then compare with corresponding reset and GDSC entries.

## `sources/bpf-next/drivers/clk/qcom/gcc-mdm9607.c`
Defines the GCC driver for `qcom,gcc-mdm9607`. This file builds a smaller Qualcomm clock tree centered on PLL roots (`gpll0`, `gpll1`, `gpll2`, `bimc_pll`), rate generators for BLSP, SDCC, USB, crypto, APSS/NoC/BIMC paths, then branch gates and reset lines exported through `gcc_mdm9607_clocks[]` and `gcc_mdm9607_resets[]`.

Important visible structure:
- Uses both alpha PLLs (`gpll0_early`, `gpll2_early`) and classic PLLs (`gpll1`, `bimc_pll`), with vote clocks (`gpll1_vote`, `bimc_pll_vote`) to model shared enable control.
- Parent maps are organized by available roots: XO-only, XO+GPLL0, XO+GPLL0+GPLL1+sleep, XO+GPLL0+BIMC, etc.
- Major peripheral families are BLSP QUP I2C/SPI/UART, SDCC1/2, USB HS/HSIC, crypto, GP clocks, and a few system fabric clocks.
- `pcnoc_bfdcd_clk_src` is flagged `CLK_IS_CRITICAL`; `bimc_ddr_clk_src` is `CLK_GET_RATE_NOCACHE`, indicating hardware-managed or frequently changing rate state.
- The probe path manually votes for GPLL0 (`regmap_update_bits(..., 0x45000, BIT(0), BIT(0))`) before `qcom_cc_really_probe()`; the comment says this is needed by `acpuclock`.

Dependencies and integration role:
- Depends on Qualcomm CC helpers plus `qcom,gcc-mdm9607.h` for exported clock/reset IDs.
- `qcom_cc_map()`/`qcom_cc_really_probe()` are used instead of the simpler `qcom_cc_probe()`, because the driver needs a pre-probe register write to force GPLL0 on.
- Exposes only clocks and resets in the visible code; no GDSC table is registered here.

Risks and study notes:
- Some vote bits are non-obvious, explicitly called out by comments, e.g. `gpll2_early` uses `BIT(3)` “apparently it's not 2”; these SoC-specific quirks are likely failure points during porting.
- Many BLSP definitions differ only by register offset, so indexing mistakes in source/branch/reset tables are the main maintenance hazard.
- `gcc_apss_tcu_clk` is backed by `bimc_ddr_clk_src` in the branch definition, while a separate `apss_tcu_clk_src` also exists; that asymmetry is worth checking first if APSS TCU clock behavior looks wrong.
- Good study path: compare how a simple peripheral clock is built (`blsp1_qup1_i2c_apps_clk_src` + branch) versus a more special-case clock (`gpll1` + `gpll1_vote` + parent maps).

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
