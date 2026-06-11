# Research: sources/bpf-next/arch/nios2/include/asm/delay.h

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/nios2/include/asm/delay.h`
- Purpose/integration: arch delay header layering Nios II specifics onto `asm-generic/delay.h`.
- Key symbols/deps: exports `loops_per_jiffy` and leaves `__bad_udelay` / `__bad_ndelay` undefined so misuse fails at link time.
- Study notes: actual busy-wait machinery is generic; this file supplies arch declarations only.
