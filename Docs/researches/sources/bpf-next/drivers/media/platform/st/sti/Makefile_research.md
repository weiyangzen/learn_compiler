# Research: sources/bpf-next/drivers/media/platform/st/sti/Makefile

Source group: `group-002214-ba4448a030d1`
Grouped report: `Docs/researches/groups/group-002214-ba4448a030d1_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/Makefile`
STi subtree build aggregator. It includes `bdisp/`, `delta/`, `hva/`, and also `stm32/`; that last entry looks inconsistent with the sibling layout shown by `drivers/media/platform/st/Makefile` and `st/Kconfig`, so it is a visible build-layout risk unless a matching `sti/stm32/` directory exists outside the prompt. Integration role is build glue only.
