# Research: sources/bpf-next/include/soc/imx/revision.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/imx/revision.h`
Defines common i.MX silicon revision constants and declares revision query functions for several SoCs plus generic `imx_get_soc_revision()` and `imx_print_silicon_rev()`.

Integration role is SoC revision detection/reporting. Risks are mainly caller-side interpretation of `IMX_CHIP_REVISION_UNKNOWN`. Study note: the numeric encoding is consistent (`major.minor` packed as hex), making it easy to compare revisions in code.
