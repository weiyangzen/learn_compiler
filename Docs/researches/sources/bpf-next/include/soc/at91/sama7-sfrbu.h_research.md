# Research: sources/bpf-next/include/soc/at91/sama7-sfrbu.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/at91/sama7-sfrbu.h`
Defines SAMA7 backup-unit SFR offsets and bits under `CONFIG_SOC_SAMA7`. Main symbols are `AT91_SFRBU_PSWBU` fields and `AT91_FRBU_DDRPWR` state. The write key `AT91_SFRBU_PSWBU_PSWKEY` is explicit.

Integration role is backup power-switch and DDR power-state control. Risks are config-guarded visibility and the likely typo/inconsistency in the `AT91_FRBU_*` prefix versus `SFRBU`, which is worth verifying in users. Study note: write-key semantics suggest this block is safety-sensitive.
