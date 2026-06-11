# Research: sources/bpf-next/drivers/firmware/efi/efibc.c

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/efi/efibc.c`
- Purpose: EFI Bootloader Control module that writes reboot intent and optional one-shot boot target into EFI variables on restart/shutdown.
- Important symbols: `efibc_set_variable()`, reboot notifier `efibc_reboot_notifier_call()`, module init/exit.
- Dependencies: EFI `set_variable` runtime service, reboot notifier chain, UCS2 string handling.
- Integration role: user-visible reboot-string bridge for compliant bootloaders using `LoaderEntryOneShot` and `LoaderEntryRebootReason`.
- Risks: copies reboot command bytes directly into UCS2 code units by widening ASCII bytes; non-ASCII reboot strings are not meaningfully encoded.
