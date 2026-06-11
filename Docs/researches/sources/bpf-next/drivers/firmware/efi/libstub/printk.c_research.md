# Research: sources/bpf-next/drivers/firmware/efi/libstub/printk.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/printk.c`
- Purpose: UTF-8/UTF-16 console output and EFI-stub-local `printk` formatting gate by log level.
- Important symbols/config: `efi_loglevel`, `efi_char16_puts()`, `efi_puts()`, `efi_printk()`, `utf8_to_utf32()`.
- Dependencies: simple text output protocol, `vsnprintf`, kernel loglevel prefix helpers.
- Integration role: common diagnostics layer used across the stub before the normal kernel console exists.
- Risks/study notes: messages above 255 bytes are truncated with an explicit marker; newline translation inserts CR before LF for EFI console compatibility.
