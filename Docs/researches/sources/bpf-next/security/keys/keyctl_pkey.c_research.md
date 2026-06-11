# Research: sources/bpf-next/security/keys/keyctl_pkey.c

Source group: `group-004197-9e1b14e31595`
Grouped report: `Docs/researches/groups/group-004197-9e1b14e31595_research.md`

## `sources/bpf-next/security/keys/keyctl_pkey.c`
- Purpose: implements `KEYCTL_PKEY_*` operations for asymmetric key query, encrypt/decrypt/sign, and verify.
- Important symbols/config: `kernel_pkey_params`, `keyctl_pkey_params_parse()`, `keyctl_pkey_params_get()`, `keyctl_pkey_params_get_2()`. Accepted info tokens are `enc=` and `hash=`.
- Dependencies: requires keys whose type provides `asym_query`, `asym_eds_op`, and/or `asym_verify_signature`; permissions come from `lookup_user_key(id, 0, KEY_NEED_SEARCH)`.
- Integration role: sits between the generic `keyctl()` dispatcher and asymmetric key type backends, validating buffer sizes against `struct kernel_pkey_query` limits before invoking key type callbacks.
- Risks: parameter parsing rejects duplicate tokens and unknown options, but `_info` is required to be well-formed userspace text; buffer size checks are strict and op-specific, so backend size contracts must stay aligned with `asym_query`; `keyctl_pkey_params_get()` leaks responsibility to always call `keyctl_pkey_params_free()`.
- Study notes: query first to understand max sizes, then compare how `KEYCTL_PKEY_ENCRYPT/DECRYPT/SIGN` share `keyctl_pkey_e_d_s()` while verify is separate because it has two inputs.
