# Research: sources/bpf-next/drivers/phy/intel/Kconfig

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/intel/Kconfig`
- Purpose: Build-time selection for Intel Keem Bay and Lightning Mountain PHY drivers.
- Important symbols/configuration: `PHY_INTEL_KEEMBAY_EMMC`, `PHY_INTEL_KEEMBAY_USB`, `PHY_INTEL_LGM_COMBO`, `PHY_INTEL_LGM_EMMC`. Keem Bay entries select `REGMAP_MMIO`; LGM combo selects `MFD_SYSCON`, `REGMAP`, and `GENERIC_PHY`.
- Dependencies/integration: Distinguishes ARM Keem Bay vs x86/COMPILE_TEST Lightning Mountain platforms and indicates whether drivers are modular or built-in bools.
- Risks/study notes: `PHY_INTEL_LGM_COMBO` is `bool`, not `tristate`, so it cannot be built as a module.
