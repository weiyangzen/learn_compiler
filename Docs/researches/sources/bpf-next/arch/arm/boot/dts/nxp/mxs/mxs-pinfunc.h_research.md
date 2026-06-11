# Research: sources/bpf-next/arch/arm/boot/dts/nxp/mxs/mxs-pinfunc.h

Source group: `group-000690-de23b8b082c2`
Grouped report: `Docs/researches/groups/group-000690-de23b8b082c2_research.md`

## `sources/bpf-next/arch/arm/boot/dts/nxp/mxs/mxs-pinfunc.h`
- Purpose: Shared MXS pinctrl electrical-property constants.
- Important symbols/configuration: Defines `MXS_DRIVE_*`, `MXS_VOLTAGE_*`, and `MXS_PULL_*` enumerations for DT properties `fsl,drive-strength`, `fsl,voltage`, and `fsl,pull-up`.
- Dependencies: Included by `imx23-pinfunc.h` and `imx28-pinfunc.h`; consumed transitively by DTS pinctrl nodes.
- Integration role: Separates common electrical settings from SoC-specific mux tables, keeping the per-SoC headers focused on mux selectors.
- Risks and study notes: These numeric values are binding ABI. Changing them would reinterpret existing DTS files. There is no validation logic here; correctness depends on matching the driver’s expected encoding.
