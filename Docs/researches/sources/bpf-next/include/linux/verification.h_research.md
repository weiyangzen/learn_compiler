# Research: sources/bpf-next/include/linux/verification.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/verification.h`
Purpose: kernel signature-verification API and trust-keyring selectors. Important symbols: special trusted-keyring sentinel pointers, `system_keyring_id_check()`, `enum key_being_used_for`, PKCS#7 and PE verification prototypes gated by config. Dependencies: key management, PKCS#7, optional PE verifier. Integration role: shared entry points for module/firmware/kexec/key/BPF signature validation. Risks: keyring selector macros are encoded as small pointer sentinels, so callers must not treat them as real `struct key *`; supported APIs vanish behind config guards. Study notes: usage enum is part of policy context and may affect key restrictions or audit behavior.
