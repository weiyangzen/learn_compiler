# Research: sources/bpf-next/drivers/net/phy/mscc/mscc_serdes.c

Source group: `group-002698-56595c8780e7`
Grouped report: `Docs/researches/groups/group-002698-56595c8780e7_research.md`

## `sources/bpf-next/drivers/net/phy/mscc/mscc_serdes.c`
- Purpose: programs the 6G SerDes/PLL calibration sequence used by package-based VSC85xx parts for SGMII/QSGMII host-side bring-up. The file is almost entirely a scripted hardware state machine implemented through CSR writes and poll loops.
- Important symbols: small helpers like `vsc85xx_sd6g_*_wr()` encode specific CSR blocks; `pll5g_detune()` / `pll5g_tune()` manipulate LCPLL gain; `vsc85xx_sd6g_config_v2()` is the real algorithm, with numbered comments describing reset, FoJi frequency offset, IB calibration, mission-mode restore, and final mode selection.
- Dependencies: relies on the CSR/package access helpers from `mscc_main.c` (`vsc85xx_csr_read/write`, `phy_update_mcb_s6g`, `phy_commit_mcb_s6g`, `phy_base_read/write`, `vsc8584_cmd`) plus register definitions in `mscc.h` and `mscc_serdes.h`.
- Integration role: called from the host-SerDes config paths in `mscc_main.c` after MAC interface mode is set. It is a required subroutine of package initialization for several advanced PHY variants.
- Risks: sequencing is fragile and very stateful; large amounts of analog tuning are encoded as raw constants with minimal abstraction; poll loops use hard timeouts and assume hardware progresses; errors can strand the lane/PLL between reset and mission mode.
- Study notes: the step comments inside `vsc85xx_sd6g_config_v2()` are the best documentation available. Treat the helper functions as write-formatters; almost all behavior lives in the order and parameterization of the main sequence.
