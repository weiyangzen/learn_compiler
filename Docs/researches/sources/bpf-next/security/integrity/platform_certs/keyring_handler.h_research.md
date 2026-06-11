# Research: sources/bpf-next/security/integrity/platform_certs/keyring_handler.h

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/integrity/platform_certs/keyring_handler.h`
- Purpose: declarations for platform certificate handlers plus a reusable DMI quirk macro.
- Important symbols: prototypes for handler selectors and blacklist helpers; `UEFI_QUIRK_SKIP_CERT(vendor, product)` macro expands to a DMI match initializer.
- Dependencies/config: depends only on EFI types in visible code.
- Integration role: shared header for UEFI/PowerPC/platform certificate loader code.
- Risks/study notes: header declares non-`uefi_` blacklist helpers while the implementation shown defines `uefi_*` static helpers instead, so some declarations are likely for other translation units not included here.
