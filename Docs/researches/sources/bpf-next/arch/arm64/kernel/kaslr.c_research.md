# Research: sources/bpf-next/arch/arm64/kernel/kaslr.c

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/kaslr.c`
Purpose: late confirmation/reporting of whether arm64 KASLR is active. Important symbols are `__kaslr_is_enabled`, `kaslr_init()`, and the placeholder early param handler `parse_nokaslr()`. Dependencies include `kaslr_disabled_cmdline()` and `kaslr_offset()` supplied elsewhere by early boot code. Integration role: this converts early boot placement into visible kernel state/logging. Risks are mostly diagnostic: “disabled due to lack of seed” is inferred from placement modulo `MIN_KIMG_ALIGN`. Study notes: the real offset generation is in PI early boot code, not here.
