# Research: sources/bpf-next/security/keys/trusted-keys/trusted_caam.c

Source group: `group-004197-9e1b14e31595`
Grouped report: `Docs/researches/groups/group-004197-9e1b14e31595_research.md`

## `sources/bpf-next/security/keys/trusted-keys/trusted_caam.c`
- Purpose: CAAM-backed trusted-key backend using CAAM blob encapsulation/decapsulation, with optional protected-key metadata.
- Important symbols/config: `blobifier`, `KEYMOD`, `get_pkey_options()`, `is_key_pkey()`, `trusted_caam_seal()`, `trusted_caam_unseal()`, `trusted_key_caam_ops`. Assertions tie payload/blob limits to CAAM limits.
- Dependencies: `soc/fsl/caam-blob.h`, `struct caam_blob_info`, `struct caam_pkey_info`, and common trusted-key payload structures.
- Integration role: one backend plugged into `trusted_core.c` through `trusted_key_ops`, registering `key_type_trusted` after CAAM blob support init.
- Risks: option parse failures in `trusted_caam_seal/unseal` return `0` instead of an error after `get_pkey_options()` failure, which looks suspicious because it can mask invalid input; the `"pk"` mode repacks metadata into `p->key` instead of truly unsealing the payload; backend is explicitly non-migratable.
- Study notes: distinguish normal seal/unseal from the protected-key path detected by `pk`; it changes semantics from “recover plaintext key” to “return metadata plus blob”.
