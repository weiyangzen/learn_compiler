# Research: sources/bpf-next/include/dt-bindings/clock/bcm63268-clock.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/bcm63268-clock.h`
Purpose: BCM63268 main and timer/test clock IDs. Important symbols: `BCM63268_CLK_*` functional clocks and `BCM63268_TCLK_*` timer/test/reference sources. Dependencies/integration: used by the BCM63268 clock controller driver to resolve both standard gates and special timing clocks. Risks/study notes: two namespaces in one file, both sparse; `TCLK` values are not continuations of `CLK` values.
