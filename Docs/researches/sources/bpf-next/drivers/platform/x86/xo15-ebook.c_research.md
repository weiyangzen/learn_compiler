# Research: sources/bpf-next/drivers/platform/x86/xo15-ebook.c

Source group: `group-003094-779efab20b91`
Grouped report: `Docs/researches/groups/group-003094-779efab20b91_research.md`

## `sources/bpf-next/drivers/platform/x86/xo15-ebook.c`
Purpose: ACPI input-switch driver for the OLPC XO-1.5 ebook/tablet-mode switch. Important symbols: ACPI HID `XO15EBK`, state fetch helper `ebook_send_state()`, ACPI notify handler `ebook_switch_notify`, and add/remove hooks in `xo15_ebook_driver`. Dependencies: ACPI namespace evaluation (`EBK` method), input subsystem switch events (`SW_TABLET_MODE`), wake GPE handling, and suspend/resume PM hooks. Integration role: binds to an ACPI device, registers an input device, reports current tablet-mode state, and refreshes on ACPI notifications or resume. Risks: if ACPI integer evaluation fails, state reporting fails with `-EIO`; the driver manually manages input allocation/freeing rather than devm; wake handling assumes valid ACPI wake metadata. Study notes: `!state` mapping means firmware returns the inverse of Linux’s `SW_TABLET_MODE` meaning.
