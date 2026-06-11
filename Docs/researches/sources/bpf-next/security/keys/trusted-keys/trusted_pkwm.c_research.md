# Research: sources/bpf-next/security/keys/trusted-keys/trusted_pkwm.c

Source group: `group-004197-9e1b14e31595`
Grouped report: `Docs/researches/groups/group-004197-9e1b14e31595_research.md`

## `sources/bpf-next/security/keys/trusted-keys/trusted_pkwm.c`
- Purpose: PKWM backend for IBM PowerVM wrapping/unwrapping of trusted keys.
- Important symbols/config: `getoptions()` for `wrap_flags=`, `trusted_options_alloc()`, `trusted_pkwm_seal()`, `trusted_pkwm_unseal()`, `trusted_pkwm_init()`, `pkwm_trusted_key_ops`.
- Dependencies: `asm/plpks.h` APIs `plpks_wrap_object()`, `plpks_unwrap_object()`, `plpks_wrapping_is_supported()`, and `plpks_gen_wrapping_key()`.
- Integration role: another `trusted_key_ops` backend chosen by `trusted_core.c`, registering the common `trusted` key type when Power wrapping support is present.
- Risks: temporary buffers are page-aligned to 4096 and copied around manually; option validation only allows `wrap_flags <= 2`; backend is non-migratable and tied to platform firmware support.
- Study notes: unlike TPM/TEE, this backend has minimal policy surface and mostly delegates to platform wrapping primitives.
