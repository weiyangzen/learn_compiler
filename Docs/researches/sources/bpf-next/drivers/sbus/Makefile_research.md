# Research: sources/bpf-next/drivers/sbus/Makefile

Source group: `group-003165-8ccead43cb97`
Grouped report: `Docs/researches/groups/group-003165-8ccead43cb97_research.md`

## `sources/bpf-next/drivers/sbus/Makefile`
- Purpose: top-level SBUS driver build entry.
- Important configuration: `obj-$(CONFIG_SBUSCHAR) += char/`.
- Dependencies: gated by `CONFIG_SBUSCHAR`.
- Integration role: delegates all visible content here to the `drivers/sbus/char` subtree.
- Risks: none in code; build inclusion only.
- Study notes: this subset contains only the `char` subdirectory hook.
