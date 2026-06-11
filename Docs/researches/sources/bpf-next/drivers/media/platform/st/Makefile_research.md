# Research: sources/bpf-next/drivers/media/platform/st/Makefile

Source group: `group-002214-ba4448a030d1`
Grouped report: `Docs/researches/groups/group-002214-ba4448a030d1_research.md`

## `sources/bpf-next/drivers/media/platform/st/Makefile`
Top-level build aggregator for ST media platform subdirectories. It unconditionally descends into `sti/bdisp/`, `sti/delta/`, `sti/hva/`, and `stm32/`, showing that directory-level inclusion is split between nested `sti` subtrees and a sibling `stm32` subtree. Integration role is build wiring only.
