# Research: sources/bpf-next/drivers/clk/qcom/gcc-apq8084.c

Source group: `group-001129-1a64c8d580c0`
Grouped report: `Docs/researches/groups/group-001129-1a64c8d580c0_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-apq8084.c`
- Purpose: global clock-controller driver for APQ8084. It defines SoC-wide PLLs, root clock generators, peripheral branch clocks, GDSC power domains, reset lines, and probe-time board clock registration.
- Important symbols/configuration: three PLLs (`gpll0`, `gpll1`, `gpll4`) each have a separate vote clock (`*_vote`), showing the older Qualcomm pattern where consumers vote the PLL on through shared enable bits. Parent maps such as `gcc_xo_gpll0_map`, `gcc_xo_pcie_map`, and `gcc_xo_sata_*_map` feed many `clk_rcg2` sources for NOC, BLSP QUP/UART, CE, GP, PCIe, SATA, SDCC, UFS, USB, TSIF, and PDM clocks.
- Rate programming: frequency tables contain both integer and fractional divider encodings, including values like `2.5`, `3.5`, `9.5`, and `12.5`, so peripheral timing depends on the `F(...)` macro semantics and the selected `mnd_width`/`hid_width`. SDCC clocks use `clk_rcg2_floor_ops`, reflecting floor-rate style selection rather than plain shared ops.
- Dependencies: uses Qualcomm GCC support headers (`common.h`, `clk-pll.h`, `clk-rcg.h`, `clk-branch.h`, `reset.h`, `gdsc.h`) plus DT clock/reset bindings for APQ8084. Several parents are external firmware clocks by name, such as `pcie_pipe`, `sata_rx_clk`, `sata_asic0_clk`, and UFS symbol clocks.
- Integration role: `gcc_apq8084_probe()` first registers two synthetic board-level parents, `xo_board` at 19.2 MHz and `sleep_clk`, then calls `qcom_cc_probe()`. `gcc_apq8084_clocks[]`, `gcc_apq8084_gdscs[]`, and `gcc_apq8084_resets[]` together expose the clock/reset/power-domain ABI for the SoC.
- Power/reset coverage: the file includes four GDSCs (`usb_hs_hsic`, `pcie0`, `pcie1`, `usb30`) and a large reset map spanning interconnects, peripherals, PHYs, bus timeouts, and restart lines. Some reset entries are bit-specific within a shared register, e.g. `GCC_MPM_AHB_RESET` and `GCC_MPM_NON_AHB_RESET`.
- Risks: this driver is large and repetitive, especially around BLSP instances, so copy/paste drift is a maintenance risk. Branches mix plain, voted, and external-parent styles; using the wrong halt semantics or parent source would cause subtle enable/rate bugs. Probe assumes existing PLL register state and does not visibly program PLL parameters here.
- Study notes: the recurring pattern is `PLL/vote -> parent map -> RCG source -> branch gate -> export table`. For APQ8084 specifically, the board-clock registration in probe is not incidental; it is required because many `clk_parent_data` entries refer to firmware names rather than locally declared fixed clocks.
