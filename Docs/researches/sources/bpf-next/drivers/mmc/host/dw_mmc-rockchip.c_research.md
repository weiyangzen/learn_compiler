# Research: sources/bpf-next/drivers/mmc/host/dw_mmc-rockchip.c

Source group: `group-002317-c76e4ace749c`
Grouped report: `Docs/researches/groups/group-002317-c76e4ace749c_research.md`

## `sources/bpf-next/drivers/mmc/host/dw_mmc-rockchip.c`
- Purpose: Rockchip-specific DW MSHC timing/tuning support, including both external clock-phase clocks and internal phase-register programming.
- Important symbols/config: `struct dw_mci_rockchip_priv_data`, internal timing register helpers `rockchip_mmc_get/set_internal_phase()`, `dw_mci_rk3288_set_ios()`, `dw_mci_rk3288_execute_tuning()`, DT parsers `dw_mci_rk3288_parse_dt()` and `dw_mci_rk3576_parse_dt()`, and runtime PM save/restore of internal phases.
- Dependencies: DW core hooks, clock framework, OF properties like `"rockchip,desired-num-phases"` and `"rockchip,default-sample-phase"`, optional sample/drive clocks.
- Integration role: supplies per-SoC tuning and phase control policy while reusing the generic DW request/DMA engine.
- Risks: tuning is heuristic and skips ahead after failures to save time; that assumes sufficiently wide bad regions. Internal-phase calculation depends on correct parent clocking and fixed delay-element assumptions (`60 ps`), explicitly noted as approximate.
- Study notes: this file has two hardware models: classic RK3288-style external phase clocks and RK3576-style internal programmable phases. Runtime suspend/resume preserves only the latter.
