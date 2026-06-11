# Research: sources/bpf-next/security/integrity/platform_certs/load_powerpc.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/integrity/platform_certs/load_powerpc.c`
- Purpose: PowerPC secure-variable loader that reads firmware db/dbx/trustedcadb/moduledb lists, parses ESL data, and routes entries to appropriate keyrings/blacklists.
- Important symbols: `get_cert_list()` reads secvars with a size probe then a second fetch; `load_powerpc_certs()` handles supported implementations, optional 8-byte PLPKS timestamp prefix, and per-variable parse/dispatch.
- Dependencies/config: requires `secvar_ops`, PowerPC secure boot/secvar support, `parse_efi_signature_list()`, and handler selectors from `keyring_handler.h`.
- Integration role: PowerPC analog to UEFI db/dbx/MOK import, with extra CA and module-signing databases.
- Risks/study notes: unsupported secvar formats abort all loading; parsing errors are logged but mostly non-fatal after fetch succeeds; the `extract_esl` macro mutates both pointer and size and is worth tracing carefully.
