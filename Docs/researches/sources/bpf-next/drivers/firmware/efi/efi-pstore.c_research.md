# Research: sources/bpf-next/drivers/firmware/efi/efi-pstore.c

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/efi/efi-pstore.c`
- Purpose: pstore backend storing crash logs in EFI variables.
- Important symbols: module params `record_size`, `pstore_disable`; `efi_pstore_read()`, `efi_pstore_write()`, `efi_pstore_erase()`, `efivars_pstore_init()/exit()`.
- Dependencies: efivar runtime API and locking, pstore core, UCS2 conversion. Requires write-capable variables support.
- Integration role: persistent crash/dmesg storage in firmware variable space under `LINUX_EFI_CRASH_GUID`.
- Risks: record naming is format-sensitive and backward-compatible with older naming schemes. Variable enumeration depends on firmware `GetNextVariable()` quirks; code hardcodes a 512-byte probe size due to buggy firmware.
