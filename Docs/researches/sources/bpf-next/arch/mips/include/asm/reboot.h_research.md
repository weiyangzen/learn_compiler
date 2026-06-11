# Research: sources/bpf-next/arch/mips/include/asm/reboot.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/reboot.h`
- Purpose: arch-level reboot/halt function-pointer hooks.
- Key symbols: `_machine_restart`, `_machine_halt`.
- Integration/risk: platform code installs these callbacks; generic reboot paths call through them. Risk is simply that they are mutable global hooks.
