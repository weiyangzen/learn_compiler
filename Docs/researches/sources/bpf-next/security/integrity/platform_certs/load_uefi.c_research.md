# Research: sources/bpf-next/security/integrity/platform_certs/load_uefi.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/integrity/platform_certs/load_uefi.c`
- Purpose: UEFI runtime-services loader for db, dbx, MokListXRT, and MokListRT certificates/hashes.
- Important symbols: `uefi_skip_cert[]` DMI quirk table for T2 Macs; `uefi_check_ignore_db()` honors shim’s `MokIgnoreDB`; `get_cert_list()` does EFI variable size probe/read; `load_moklist_certs()` prefers EFI MOKvar config table before raw variable; `load_uefi_certs()` orchestrates all imports.
- Dependencies/config: EFI runtime services, DMI, secure boot state, shim lock GUID, and platform/machine/blacklist handlers.
- Integration role: main x86/UEFI trust-anchor and revocation ingestion path for integrity keyrings.
- Risks/study notes: returns `false` from an `int` function on some early exits, effectively `0`; MOKx is only trusted when secure boot is enabled; firmware quirks are safety-critical because reading some vars can crash runtime services.
