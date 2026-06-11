# Research: sources/bpf-next/arch/mips/mobileye/Kconfig

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mobileye/Kconfig`
- Purpose: Kconfig entry point for Mobileye EyeQ MIPS platforms and optional FIT image device-tree inclusion.
- Important symbols/config: `choice` among `MACH_EYEQ5`, `MACH_EYEQ6H`, `MACH_EYEQ6LPLUS`; `FIT_IMAGE_FDT_EPM5` depends on `MACH_EYEQ5` and controls inclusion of the EPM5 FDT in a FIT image.
- Dependencies/integration: gated by `if EYEQ`; feeds build-time platform selection and image composition.
- Risks/study notes: this file only selects variants; no runtime code here. The FIT-related option assumes U-Boot consumption.
