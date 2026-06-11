# Research: sources/bpf-next/security/integrity/platform_certs/keyring_handler.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/integrity/platform_certs/keyring_handler.c`
- Purpose: maps known EFI signature-list GUIDs to concrete actions such as loading certs into keyrings, blacklisting hashes, or adding revocations.
- Important symbols: `get_handler_for_db()`, `get_handler_for_mok()`, `get_handler_for_ca_keys()`, `get_handler_for_code_signing_keys()`, `get_handler_for_dbx()`; helpers `uefi_blacklist_x509_tbs()`, `uefi_blacklist_binary()`, `uefi_revocation_list_x509()`.
- Dependencies/config: depends on EFI GUID constants, blacklist helpers, secondary/platform/machine keyring loaders, and `CONFIG_INTEGRITY_MACHINE_KEYRING`.
- Integration role: policy table between parsed ESL GUID types and kernel trust stores / blacklist behavior.
- Risks/study notes: only a small set of GUIDs is recognized; unrecognized types are silently ignored by returning `NULL`, which is safe but may hide unsupported firmware content.
