# Research: sources/bpf-next/security/keys/trusted-keys/Kconfig

Source group: `group-004197-9e1b14e31595`
Grouped report: `Docs/researches/groups/group-004197-9e1b14e31595_research.md`

## `sources/bpf-next/security/keys/trusted-keys/Kconfig`
- Purpose: Kconfig for selecting trusted-key backends and the common `HAVE_TRUSTED_KEYS` capability.
- Important symbols/config: `TRUSTED_KEYS_TPM`, `TRUSTED_KEYS_TEE`, `TRUSTED_KEYS_CAAM`, `TRUSTED_KEYS_DCP`, `TRUSTED_KEYS_PKWM`, and the fallback comment when no backend is selected.
- Dependencies: each backend depends on its hardware/software provider (`TCG_TPM`, `TEE`, `CRYPTO_DEV_FSL_CAAM_JR`, `CRYPTO_DEV_MXS_DCP`, `PSERIES_PLPKS`) and some select crypto/ASN.1 support.
- Integration role: controls which backend implementations are compiled into the trusted-key module and whether `trusted_core.c` has source options to choose from.
- Risks: `default y` on backend booleans means backend availability may vary by platform config rather than explicit user choice; TPM backend additionally selects ASN.1/OID helpers required by TPM2 blob encoding.
- Study notes: map these symbols directly to the source files in `trusted-keys/Makefile` and to the source-selection logic in `trusted_core.c`.
