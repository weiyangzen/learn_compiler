# Research: sources/bpf-next/drivers/clk/qcom/segcc-nord.c

Source group: `group-001161-f85eba8a946b`
Grouped report: `Docs/researches/groups/group-001161-f85eba8a946b_research.md`

## `sources/bpf-next/drivers/clk/qcom/segcc-nord.c`
Purpose: Nord “SE GCC” clock-controller driver for serial engines, Ethernet MACs, QUPv3 wrappers, and related power domains.

Important symbols/configuration: Four fixed LUCID_OLE PLLs (`se_gcc_gpll0/2/4/5`) seed multiple parent maps. The file defines Ethernet clocks for EMAC0/1 (`*_phy_aux`, `*_ptp`, `*_rgmii`, `*_eee`) and a large set of QUPv3 wrapper source clocks (`se_gcc_qupv3_wrap{0,1}_s{0..6}_clk_src`) using DFS-aware RCGs. Branch gates for wrappers, cores, AHBs, and serial engines are published through `se_gcc_nord_clocks[]`. `se_gcc_emac0_gdsc` and `se_gcc_emac1_gdsc` model power domains, while `se_gcc_nord_dfs_clocks[]` registers DFS metadata.

Dependencies/integration: Uses QCOM CC framework plus GDSC support. Integrates DT clock IDs, reset IDs, and DFS driver data through `qcom_cc_driver_data`.

Risks: This file is register-dense and repetitive; source/branch mismatches are the main maintenance risk. QUPv3 source clocks intentionally use `clk_rcg2_shared_no_init_park_ops`, so understanding hardware-owned initialization matters when debugging unexpected rates. The many PLL parents make parent-map correctness especially important.

Study notes: This is a representative high-complexity QCOM CC driver: fixed PLL catalog, many shared RCGs, optional DFS exposure, and GDSC integration in one descriptor. The QUPv3 source-clock patterns are the most reusable part.
