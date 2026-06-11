# Research: sources/bpf-next/drivers/firmware/efi/libstub/secureboot.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/secureboot.c`
- Purpose: determine effective Secure Boot mode, including shim override handling.
- Important symbols/config: `efi_get_secureboot()`, shim GUID/name `MokSBStateRT`.
- Dependencies: generic secureboot mode helper `efi_get_secureboot_mode()`, EFI variable services.
- Integration role: gates unsafe stub features like command-line DTB loading and propagates secure-boot status into boot params.
- Risks/study notes: treats inability to determine state as security-sensitive and reports unknown; honors shim insecure mode only for non-volatile-cleared runtime variable state.
