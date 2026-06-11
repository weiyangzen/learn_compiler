# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-intel-plat.c

Source group: `group-002652-8120a4ad1868`
Grouped report: `Docs/researches/groups/group-002652-8120a4ad1868_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-intel-plat.c`
Purpose: small OF/platform glue for Intel Keem Bay DWMAC, mainly clock setup around the generic stmmac driver. Important symbols: `struct intel_dwmac_data`, `kmb_data`, and `intel_eth_plat_probe()` which enables/configures `tx_clk`, adjusts `clk_ptp_ref`, and passes TX-rate helpers through `plat_dat`. Dependencies/integration: uses DT parsing from stmmac, `devm_clk_get`, and `stmmac_dvr_probe`; removal disables the TX clock after `stmmac_pltfr_remove()`. Risks/study notes: clock rate mismatches are actively corrected; failure paths unwind only the TX clock because the rest is devm-managed.
