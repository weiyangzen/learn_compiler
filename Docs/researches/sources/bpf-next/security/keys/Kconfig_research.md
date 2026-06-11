# Research: sources/bpf-next/security/keys/Kconfig

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/keys/Kconfig`
- Purpose: configuration surface for the kernel key retention subsystem and optional key types/features.
- Important symbols/config: `KEYS` root option; request cache, persistent keyrings, `BIG_KEYS`, `TRUSTED_KEYS`, `ENCRYPTED_KEYS`, optional user-provided decrypted data, DH operations, and key notifications.
- Dependencies/config: feature options select crypto primitives and related subsystems such as `TMPFS`, `WATCH_QUEUE`, `CRYPTO_DH`, `CRYPTO_KDF800108_CTR`.
- Integration role: determines which key types/syscalls/build directories are compiled and what crypto helpers are available.
- Risks/study notes: `USER_DECRYPTED_DATA` materially changes encrypted-key security posture by allowing caller-supplied plaintext key material.
