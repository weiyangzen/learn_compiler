# Research: sources/bpf-next/security/keys/trusted-keys/trusted_tee.c

Source group: `group-004197-9e1b14e31595`
Grouped report: `Docs/researches/groups/group-004197-9e1b14e31595_research.md`

## `sources/bpf-next/security/keys/trusted-keys/trusted_tee.c`
- Purpose: TEE-backed trusted-key backend using an OP-TEE trusted application for get-random, seal, and unseal.
- Important symbols/config: `TA_CMD_GET_RANDOM`, `TA_CMD_SEAL`, `TA_CMD_UNSEAL`, `struct trusted_key_tee_private`, `trusted_tee_seal()`, `trusted_tee_unseal()`, `trusted_tee_get_random()`, TEE client driver probe/remove, `trusted_key_tee_ops`.
- Dependencies: TEE client framework, shared-memory registration, session open/close, and a fixed TA UUID in the driver ID table.
- Integration role: backend registration happens from a TEE client driver probe rather than plain module init, then it registers `key_type_trusted`.
- Risks: all operations depend on successful TEE shared-memory registration and TA invocation; only OP-TEE with `TEE_GEN_CAP_REG_MEM` is matched; failures are mostly flattened to `-EFAULT` after TA errors.
- Study notes: the backend is stateful via global `pvt_data`; study `trusted_key_probe()` to understand when the trusted key type becomes available on TEE systems.
