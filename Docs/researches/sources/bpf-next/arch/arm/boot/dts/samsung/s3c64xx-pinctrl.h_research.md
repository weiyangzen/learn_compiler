# Research: sources/bpf-next/arch/arm/boot/dts/samsung/s3c64xx-pinctrl.h

Source group: `group-000690-de23b8b082c2`
Grouped report: `Docs/researches/groups/group-000690-de23b8b082c2_research.md`

## `sources/bpf-next/arch/arm/boot/dts/samsung/s3c64xx-pinctrl.h`
- Purpose: DT binding constants for Samsung S3C64xx pinctrl.
- Important symbols/configuration: Defines pull settings and function numbers `INPUT`, `OUTPUT`, `2`..`6`, `EINT`.
- Dependencies: Standalone header for S3C64xx DTS sources.
- Integration role: Provides the numeric ABI for S3C64xx pin configuration properties in device tree.
- Risks and study notes: Simpler than Exynos and S5PV210 because it lacks power-down and drive-strength enums. The external-interrupt function is `7`, not `0xf`, so it should not be mixed mentally with later Samsung families.
