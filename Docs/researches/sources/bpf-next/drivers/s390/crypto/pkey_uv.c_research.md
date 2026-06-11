# Research: sources/bpf-next/drivers/s390/crypto/pkey_uv.c

Source group: `group-003159-267af2e9bdd0`
Grouped report: `Docs/researches/groups/group-003159-267af2e9bdd0_research.md`

## `sources/bpf-next/drivers/s390/crypto/pkey_uv.c`
- Purpose: `pkey_handler` implementation for Ultravisor secret-store backed keys in protected virtualization guests.
- Important symbols: `struct uvsecrettoken` defines a local non-CCA token format with `TOKVER_UV_SECRET`; `is_uv_key()` validates supported UV secret types; `get_secret_metadata()` serializes `uv_find_secret()` through a single preallocated `uv_list`; `retrieve_secret()` fetches the actual secret payload; `uv_get_size_and_type()` maps UV secret types to protected-key sizes and `PKEY_KEYTYPE_*`; `uv_key2protkey()` retrieves the secret into caller memory; `uv_verifykey()` confirms the secret exists and reports `PKEY_TYPE_UVSECRET`.
- Dependencies/configuration: Uses `<asm/uv.h>` APIs such as `uv_find_secret()`, `uv_retrieve_secret()`, `is_prot_virt_guest()`, and UV facility bits. Init requires both protected virtualization and `BIT_UVC_CMD_RETR_SECRET`; module also requires `S390_CPU_FEATURE_UV`.
- Integration role: Registers `uv_handler` with only `key_to_protkey` and `verify_key` paths. It does not generate new keys; it surfaces existing UV-managed secrets to the pkey layer.
- Risks: `uv_key2protkey()` trusts the input token enough to call `uv_get_size_and_type()` before any explicit length check on `keylen`; correctness depends on the pkey core having already filtered with `is_uv_key()`. Only one shared `uv_secret_list` buffer exists, protected by `uv_list_mutex`, so metadata lookup is serialized. `uv_verifykey()` stores the underlying `pkeytype` into `flags`, which is semantically unusual versus other handlers.
- Study notes: The returned protected-key sizes already include WK VP bytes. This module is a thin translation layer between UV secret IDs and pkey protected-key consumers.
