# Research: sources/bpf-next/drivers/clk/qcom/camcc-sc8280xp.c

Source group: `group-001120-b23012522205`
Grouped report: `Docs/researches/groups/group-001120-b23012522205_research.md`

## `sources/bpf-next/drivers/clk/qcom/camcc-sc8280xp.c`
- Purpose: Qualcomm SC8280XP camera clock-controller driver. Functionally it resembles SC8180X but uses a different PLL mix and probe flow, and includes explicit runtime-PM orchestration around clock-controller bring-up.
- Important symbols/config: PLLs are `LUCID`/`LUCID 5LPE` (`camcc_pll0/1/3/4/5/6/7`) plus `ZONDA` (`camcc_pll2`). Export tables are `camcc_sc8280xp_clocks[]`, `camcc_sc8280xp_gdscs[]`, and `camcc_sc8280xp_resets[]`. The probe manually configures all PLLs, then force-enables `CAMCC_GDSC_CLK` at CBCR `0xc1e4` before `qcom_cc_really_probe()`.
- Dependencies: uses DT binding IDs from `qcom,sc8280xp-camcc.h`, QCOM clock/GDSC/reset helpers, and Linux runtime PM. Parent sources mix DT indices (`DT_BI_TCXO`) with firmware-name parents for always-on XO and sleep clock (`bi_tcxo_ao`, `sleep_clk`).
- Integration role: `camcc_sc8280xp_probe()` is more stateful than SC8180X: it enables runtime PM, resumes the device, maps registers, configures PLLs, keeps a gate clock on, registers the clock controller, then drops the runtime-PM reference. Error paths explicitly clear the forced-on clock and release PM state.
- Risks / sharp edges: runtime-PM sequencing is part of functional correctness here, not just power optimization. Some parent enums are represented by the same underlying `hw` source in `camcc_parent_data_1`, so “AUX” vs “EARLY” on PLL2 is not distinguished by separate visible clock objects. Several frequency tables omit a low-rate fallback entry and only list performance rates, which is fine if intentional but makes source selection more rigid. As in the other files, correctness depends on large hand-maintained register/ID tables.
- Study notes: this file is a hybrid of the two other styles: like SC7280 it manually programs PLLs in probe, but like SC8180X it has a broad reset map and larger multi-engine topology. It is a good specimen for studying how QCOM clock drivers handle runtime PM when the camera CC register block cannot be safely touched unless the power domain is resumed.
