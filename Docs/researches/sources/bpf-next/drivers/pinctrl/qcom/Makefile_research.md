# Research: sources/bpf-next/drivers/pinctrl/qcom/Makefile

Source group: `group-003024-102d1a96f76c`
Grouped report: `Docs/researches/groups/group-003024-102d1a96f76c_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/Makefile`
- Purpose: build map for Qualcomm pinctrl drivers.
- Important symbols/configuration: `pinctrl-msm.o` is the common core behind many SoC objects; each SoC family has its own translation unit; PMIC and LPASS LPI cores are also shared objects with many thin per-platform frontends. `tlmm-test.o` is gated by `CONFIG_PINCTRL_TLMM_TEST`.
- Integration role: reveals architecture of the qcom subtree: common infrastructure plus many data-centric SoC drivers.
- Risks: broad object list suggests frequent churn and high maintenance load; build correctness strongly depends on Kconfig gating.
- Study notes: useful for locating where generic behavior likely lives (`pinctrl-msm.o`, `pinctrl-lpass-lpi.o`) versus per-SoC tables.
