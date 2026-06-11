# Research: sources/bpf-next/sound/firewire/dice/dice-tcelectronic.c

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/dice/dice-tcelectronic.c`
Purpose: hardcoded stream-format tables for several TC Electronic models.

Important symbols/configuration: per-model `dice_tc_spec` tables and `snd_dice_detect_tcelectronic_formats()` using CSR model lookup. Dependencies/integration: selected directly from `dice_id_table`. Study note: model support is entirely table-driven here, which makes adding variants straightforward if exact I/O layouts are known.
