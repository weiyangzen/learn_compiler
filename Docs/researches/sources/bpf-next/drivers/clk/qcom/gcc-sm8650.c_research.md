# Research: sources/bpf-next/drivers/clk/qcom/gcc-sm8650.c

Source group: `group-001153-4c147383d0b4`
Grouped report: `Docs/researches/groups/group-001153-4c147383d0b4_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-sm8650.c`
- Purpose: SM8650 successor of the same Qualcomm GCC driver pattern, with a broader clock topology and some always-on/AO clock domains split from the main GCC domain.
- Important symbols/configuration:
  - Root PLLs include both regular and AO variants: `gcc_gpll0/_ao`, `gcc_gpll1/_ao`, `gcc_gpll3/_ao`, `gcc_gpll4/_ao`, `gcc_gpll6/_ao`, plus `gcc_gpll7`, `gcc_gpll9`, and even post-dividers for both `gpll0` domains.
  - Additional fabric compared with SM8550: QUPV3 wrap1 QSPI ref clock, QUPV3 wrap2 IBI control clocks, QUPV3 wrap3 core/QSPI path, extra wrapper-3 reset/branch entries.
  - `gcc_sm8650_clocks[]` exports both normal and AO PLL IDs, so the DT binding surface is larger.
  - Probe performs DFS registration, sets common always-on clocks, forces memory core on for both `gcc_ufs_phy_ice_core_clk` and `gcc_ufs_phy_axi_clk` via `qcom_branch_set_force_mem_core()`, then clears sleep-vote register `0x52150`.
  - GDSC control registers differ from SM8550 (`collapse_ctrl = 0x5214c` for PCIe domains), and USB GDSCs use `PWRSTS_RET_ON` instead of `PWRSTS_OFF_ON`.
- Dependencies:
  - Same Qualcomm clock-controller infrastructure as SM8550, plus `<linux/mod_devicetable.h>`.
  - DT ABI is `dt-bindings/clock/qcom,sm8650-gcc.h`; comment explicitly notes enum order must match DT clock order.
  - Uses the same generic registration path: `qcom_cc_map()`, `qcom_cc_register_rcg_dfs()`, `qcom_cc_really_probe()`, regmap helpers, and branch helpers.
- Integration role: platform-specific register/clock topology description plugged into the shared QCOM CC framework; this file extends the model to more wrappers and AO-managed roots without changing the overall integration style.
- Risks:
  - AO and non-AO PLL duplication increases chance of binding/index mixups or wrong power-domain assumptions.
  - QUPV3 wrap2/wrap3 introduce more specialized clocks (`IBI`, `QSPI`, divider-based serial sources) with different source semantics than plain `clk_rcg2`.
  - Probe relies on hard-coded keepalive and sleep-vote addresses again.
  - Reset/clock/GDSC arrays must stay consistent with DT binding IDs and hardware manuals; any drift is hard to detect statically.
- Study notes:
  - Compare against `gcc-sm8550.c` to isolate real hardware changes: AO PLL domain, wrapper 3, IBI/QSPI clocks, and altered probe/GDSC behavior.
  - This file mixes three leaf-source styles: `clk_rcg2`, PHY muxes, and read-only divider clocks used as exported sources.
  - The registration pattern is identical to SM8550, so most review effort should go into the new offsets, new clock IDs, and AO-domain additions.
