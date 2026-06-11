# Research: sources/bpf-next/security/keys/trusted-keys/trusted_core.c

Source group: `group-004197-9e1b14e31595`
Grouped report: `Docs/researches/groups/group-004197-9e1b14e31595_research.md`

## `sources/bpf-next/security/keys/trusted-keys/trusted_core.c`
- Purpose: common trusted-key type implementation and runtime backend selection.
- Important symbols/config: module params `trusted.rng` and `trusted.source`, `trusted_key_sources[]`, static calls `trusted_key_seal/unseal/get_random`, `datablob_parse()`, `trusted_instantiate()`, `trusted_update()`, `trusted_read()`, `key_type_trusted`.
- Dependencies: backend `trusted_key_ops` from TPM/TEE/CAAM/DCP/PKWM, random generation, user-style describe/read patterns, and `trusted_key_payload`.
- Integration role: this is the frontend key type seen by the rest of the key subsystem; backend files only implement seal/unseal/init/exit/random hooks.
- Risks: input format is stringly typed (`new`, `load`, `update` plus backend-specific tail options); `trusted_update()` only permits reseal of migratable keys; static-call targets are selected at init based on the first viable backend, so multi-backend builds still act like a single active source.
- Study notes: start with `init_trusted()` to see backend selection policy, then inspect `trusted_instantiate()` and `trusted_update()` to understand the userspace blob grammar.
