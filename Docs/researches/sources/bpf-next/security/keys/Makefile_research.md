# Research: sources/bpf-next/security/keys/Makefile

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/keys/Makefile`
- Purpose: object build map for the keys subsystem.
- Important symbols/config: core objects (`key.o`, `keyring.o`, `keyctl.o`, etc.), compat/DH/proc/sysctl/persistent additions, and optional subdirectories for trusted/encrypted keys.
- Dependencies/config: driven by `CONFIG_COMPAT`, `CONFIG_PROC_FS`, `CONFIG_PERSISTENT_KEYRINGS`, `CONFIG_KEY_DH_OPERATIONS`, `CONFIG_ASYMMETRIC_KEY_TYPE`, `CONFIG_BIG_KEYS`, `CONFIG_TRUSTED_KEYS`, `CONFIG_ENCRYPTED_KEYS`.
- Integration role: build-time composition of the key management subsystem.
- Risks/study notes: compat object selection is split between `compat-obj-*` and `obj-*`, so DH compat support only appears when both compat and DH configs align.
