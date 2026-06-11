# Research: sources/bpf-next/arch/arm64/boot/dts/freescale/imx952-clock.h

Source group: `group-000723-9ea3714c19d9`
Grouped report: `Docs/researches/groups/group-000723-9ea3714c19d9_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/freescale/imx952-clock.h`
- Purpose: clock ID binding header for i.MX952 with source, root, GPR selector, and clock-gate/CGC enumerations.
- Important symbols/configuration: source clocks are `0..40` and include both `IMX952_CLK_EXT` and `IMX952_CLK_EXT1/EXT2`; root clocks continue as fixed IDs `41..170`; GPR selectors are `171..178`; CGC IDs are `179..197`; many `RESERVED*` names preserve numbering gaps.
- Dependencies/integration role: numeric IDs are intended for DTS/kernel clock consumers and must track the i.MX952 clock provider/firmware definition; unlike `imx95-clock.h`, most IDs are written as explicit literals rather than base-plus-offset macros.
- Risks/study notes: explicit numbering is clearer for review but easier to break during insertions; the file mixes logical categories in one namespace, so consumers must know whether an ID names a source, root, selector, or gate; compare carefully with i.MX95 because names are similar but numbering and inventory differ.
