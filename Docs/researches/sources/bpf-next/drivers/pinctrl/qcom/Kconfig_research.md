# Research: sources/bpf-next/drivers/pinctrl/qcom/Kconfig

Source group: `group-003024-102d1a96f76c`
Grouped report: `Docs/researches/groups/group-003024-102d1a96f76c_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/Kconfig`
- Purpose: Kconfig matrix for Qualcomm pinctrl drivers, including the shared TLMM core, PMIC pinctrls, and LPASS LPI variants.
- Important symbols/configuration: `PINCTRL_MSM` selects core pinctrl/pinmux/pinconf, gpiolib IRQ-chip support, hierarchy IRQ support, and `GENERIC_PINMUX_FUNCTIONS`; many SoC-specific configs are sourced from `Kconfig.msm`. Separate configs exist for SPMI PMIC, SSBI PMIC, and LPASS LPI families.
- Dependencies: top-level guard `ARCH_QCOM || COMPILE_TEST`; many entries also depend on `ARM64`, `OF`, `SPMI`, `GPIOLIB`, or `PINCTRL_LPASS_LPI`.
- Integration role: central feature matrix controlling an unusually wide family of Qualcomm pinctrl implementations.
- Risks: large option surface increases combinatorial build/test complexity. `PINCTRL_MSM` depends on `OF`, so non-DT Qualcomm builds cannot use that core path.
- Study notes: unlike PXA, this tree distinguishes main SoC TLMM, audio-subsystem LPI pinctrl, and PMIC-side controllers as separate driver families.
