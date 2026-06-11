# Research: sources/bpf-next/arch/m68k/hp300/reboot.S

Source group: `group-000756-3aebb99b2787`
Grouped report: `Docs/researches/groups/group-000756-3aebb99b2787_research.md`

## `sources/bpf-next/arch/m68k/hp300/reboot.S`
Exports `hp300_reset` but currently implements it as `jmp hp300_reset`, i.e. an intentional infinite loop. Integration-wise `config_hp300` installs this as `mach_reset`; the source comment explicitly says reboot “doesn't work yet,” so the operational risk is obvious: any caller hangs instead of resetting hardware.
