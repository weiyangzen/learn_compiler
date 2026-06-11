# Research: sources/bpf-next/security/keys/encrypted-keys/Makefile

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/keys/encrypted-keys/Makefile`
- Purpose: build map for the encrypted-keys subsystem.
- Important symbols/config: `encrypted-keys-y := encrypted.o ecryptfs_format.o` plus trusted-master-key support via `masterkey_trusted.o` when configs align.
- Dependencies/config: driven by `CONFIG_ENCRYPTED_KEYS` and `CONFIG_TRUSTED_KEYS`.
- Integration role: bundles the encrypted key type and its eCryptfs/trusted-key helpers.
- Risks/study notes: the `masterkey-*` variable composition is slightly non-obvious; it conditionally links trusted-master support for built-in and module combinations.
