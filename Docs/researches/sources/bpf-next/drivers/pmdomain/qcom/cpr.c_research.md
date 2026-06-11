# Research: sources/bpf-next/drivers/pmdomain/qcom/cpr.c

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/qcom/cpr.c`
Purpose: Qualcomm CPR (Core Power Reduction) closed-loop voltage scaling driver exposing a `generic_pm_domain` that tracks CPU OPP/performance state and tunes regulator voltage from CPR hardware feedback. Important symbols: `struct cpr_drv`, `struct cpr_desc`, `struct fuse_corner`/`corner`, register macros for RBCPR/RBIF, IRQ path `cpr_irq_handler()`, OPP/fuse setup in `cpr_fuse_corner_init()` and `cpr_corner_init()`, and SoC data `qcs404_cpr_desc`/`qcs404_acc_desc`. Dependencies/integration: MMIO CPR block, `vdd-apc` regulator, nvmem fuse cells, OPP tables with `qcom,opp-fuse-level`, genpd attach to CPU device, optional TCSR/regmap ACC programming, debugfs, and platform DT match `"qcom,qcs404-cpr"`. Risks/study notes: lots of hardware-state coupling and sequencing around IRQ ack/nack, saved control state, and direction-aware voltage changes; correctness depends on fuse naming conventions, regulator linear step support, and OPP-required-opps mapping.
