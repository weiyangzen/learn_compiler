# Research: sources/bpf-next/drivers/pmdomain/imx/imx93-pd.c

Source group: `group-003095-1a12753607f5`
Grouped report: `Docs/researches/groups/group-003095-1a12753607f5_research.md`

## `sources/bpf-next/drivers/pmdomain/imx/imx93-pd.c`
- **Purpose:** Simple i.MX93 SRC-slice power-domain provider for individual MIX slices.
- **Important symbols/configuration:** `struct imx93_power_domain` holds genpd, MMIO base, and bulk clocks. `imx93_pd_on()` clears `SLICE_SW_CTRL_PDN_SOFT_MASK` and polls `MIX_FUNC_STAT_OFF`; `imx93_pd_off()` sets power-down and polls for `FUNC_STAT_PSW_STAT_MASK`. Probe derives initial on/off state from `FUNC_STAT_ISO_STAT_MASK` and syncs clocks before `pm_genpd_init()`.
- **Dependencies:** MMIO polling, bulk clocks, OF simple-provider registration, generic PM domains.
- **Integration role:** Exposes a direct hardware-backed provider for slice domains; blk-ctrl drivers can then sit above those domains or devices can attach directly via DT.
- **Risks:** If poll timeouts occur, clocks stay enabled on the error path in `imx93_pd_on()`. Initial-state sync depends on interpreting `FUNC_STAT_ISO_STAT_MASK` as “off”, which is hardware-specific and central to correctness.
- **Study notes:** This is much narrower than `gpcv2.c`: one MMIO block, one on/off bit, one provider per DT node.
