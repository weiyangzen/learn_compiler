# Research: sources/bpf-next/drivers/clk/qcom/gcc-sdx55.c

Source group: `group-001147-dbc714056203`
Grouped report: `Docs/researches/groups/group-001147-dbc714056203_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-sdx55.c`
Purpose: GCC driver for the SDX55 modem platform. It registers PLL roots, peripheral clock sources/gates, resets, and three power domains.

Important symbols/configuration:
- Root generation is built from `gpll0`, `gpll4`, `gpll5` and even postdiv outputs `gpll0_out_even` / `gpll4_out_even`, using `CLK_ALPHA_PLL_TYPE_LUCID`.
- Parent selection is encoded in `gcc_parent_map_{0,2,3,4,5}` and matching `gcc_parents_*`; these feed BLSP, UART, CPU support, EMAC, GP, PCIe, PDM, SDCC, and USB RCGs.
- Notable source tables include `gcc_emac_clk_src`, `gcc_emac_ptp_clk_src`, `gcc_pcie_rchng_phy_clk_src`, `gcc_usb30_master_clk_src`, and `gcc_usb3_phy_aux_clk_src`, reflecting SDX55’s modem/PCIe/USB focus.
- Branch gates cover peripheral consumer clocks (`gcc_eth_*`, `gcc_pcie_*`, `gcc_usb*`, BLSP serial, SDCC, CE1, etc.) and are exported via `gcc_sdx55_clocks[]`.
- Probe forces some clocks on: `qcom_branch_set_clk_en(regmap, 0x6d008)` and sets bits 21/22 in the same register for `GCC_CPUSS_AHB_CLK` and `GCC_CPUSS_GNOC_CLK`, then calls `qcom_cc_really_probe()`.

Dependencies/integration role:
- Integrates with the same QCOM common clock stack and DT binding IDs from `qcom,gcc-sdx55.h`.
- `gcc_sdx55_resets[]` exposes modem-relevant reset controls for EMAC, PCIe, USB30, USB3 PHY, and QUSB2 PHY.
- `usb30_gdsc`, `pcie_gdsc`, and `emac_gdsc` are the visible power domains tied into the descriptor.

Risks:
- The driver relies heavily on fixed register offsets and handwritten repetitive branch definitions; maintenance errors are likely in offset/mask pairing.
- Always-on clock programming in probe is policy, not just description; changes here can alter boot stability and power behavior.
- Some source tables are reused broadly (`ftbl_gcc_gp1_clk_src`, UART tables), so modifying one table can unintentionally affect multiple peripherals.

Study notes:
- Compared with the SDM845 file, this driver is narrower and easier to trace end-to-end.
- A useful reading path is PLL roots -> BLSP/UART clocks -> EMAC/PCIe/USB specialty clocks -> branch gates -> resets/GDSCs -> probe.
- The presence of both main and even PLL outputs is central to understanding how the frequency tables reach common transport rates like 25/50/100/200 MHz.
