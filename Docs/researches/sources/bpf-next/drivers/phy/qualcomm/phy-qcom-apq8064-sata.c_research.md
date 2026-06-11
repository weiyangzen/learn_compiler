# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-apq8064-sata.c

Source group: `group-002980-abc36c0b1d9e`
Grouped report: `Docs/researches/groups/group-002980-abc36c0b1d9e_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-apq8064-sata.c`
- Purpose: Qualcomm APQ8064 SATA PHY driver that writes a fixed PLL/PHY initialization sequence, then polls for PLL lock and TX/RX calibration completion.
- Important symbols: `struct qcom_apq8064_sata_phy`, the register block definitions for `UNIPHY_PLL_*` and `SATA_PHY_*`, helper `poll_timeout()`, and `qcom_apq8064_sata_phy_init()/exit()`.
- Dependencies/integration: uses MMIO, a `"cfg"` clock enabled at probe time, the generic PHY framework, and OF matching.
- Risks/study notes: the file is heavily magic-value driven and offers no parameterization. The timeout comment says “1 sec” but `TIMEOUT_MS` is `10000`, i.e. 10 seconds, so the code/comment pair is inconsistent.
