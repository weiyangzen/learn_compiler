# Research: sources/bpf-next/arch/arm/boot/dts/samsung/exynos-pinctrl.h

Source group: `group-000690-de23b8b082c2`
Grouped report: `Docs/researches/groups/group-000690-de23b8b082c2_research.md`

## `sources/bpf-next/arch/arm/boot/dts/samsung/exynos-pinctrl.h`
- Purpose: Shared DT binding constants for Samsung Exynos pinctrl configuration.
- Important symbols/configuration: Defines pull states, power-down behavior (`EXYNOS_PIN_PDN_*`), and family-specific drive-strength encodings for Exynos4, Exynos5260, and Exynos5420-era blocks. Also defines function numbers `EXYNOS_PIN_FUNC_INPUT/OUTPUT/2...6/EINT`.
- Dependencies: Standalone header for Samsung Exynos DTS files and Exynos pinctrl binding consumers.
- Integration role: Supplies the symbolic values used in pinctrl nodes so DTS authors avoid raw numeric encodings for pull, drive, and mux selection.
- Risks and study notes: Drive-strength values are not uniform across Exynos families; that is the key detail here. Reusing the wrong family macro set would misprogram pads despite apparently valid DTS syntax.
