# Research: sources/bpf-next/drivers/platform/x86/lenovo/ideapad-laptop.h

Source group: `group-003088-68fd7b375601`
Grouped report: `Docs/researches/groups/group-003088-68fd7b375601_research.md`

## `sources/bpf-next/drivers/platform/x86/lenovo/ideapad-laptop.h`
Purpose: public header for the IdeaPad internal notifier API. Important symbols: `enum ideapad_laptop_notifier_actions` with `IDEAPAD_LAPTOP_YMC_EVENT`, plus exported register/unregister/call notifier functions. Integration role: provides the ABI for sibling drivers such as Lenovo YMC/tablet-mode helpers to trigger callbacks into `ideapad-laptop.c`. Study notes: the surface is intentionally narrow; the only exposed event in this subset is the YMC-trigger path.
