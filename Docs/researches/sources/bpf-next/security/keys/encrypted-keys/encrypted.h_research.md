# Research: sources/bpf-next/security/keys/encrypted-keys/encrypted.h

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/keys/encrypted-keys/encrypted.h`
- Purpose: shared declarations and debug helpers for encrypted keys.
- Important symbols: `request_trusted_key()` declaration/stub and `ENCRYPTED_DEBUG` gated dump helpers for master key, plaintext, ciphertext, and HMAC.
- Dependencies/config: behavior depends on trusted-keys being built in or as module alongside encrypted keys.
- Integration role: small bridge between encrypted-key core and trusted-key support.
- Risks/study notes: debug helpers are compiled out by default; the trusted-key request stub returns `-EOPNOTSUPP`, so encrypted-key runtime behavior can degrade by config rather than missing symbol.
