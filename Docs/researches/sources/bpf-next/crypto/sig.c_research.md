# Research: sources/bpf-next/crypto/sig.c

Source group: `group-000974-2dea4a2b47c4`
Grouped report: `Docs/researches/groups/group-000974-2dea4a2b47c4_research.md`

## `sources/bpf-next/crypto/sig.c`
- Purpose: defines the `sig` crypto type for public-key signature algorithms, including transform init/exit, allocation, registration, spawn grabbing, and template instance registration.
- Important symbols/config: `crypto_sig_type`, `crypto_alloc_sig()`, `crypto_register_sig()`, `sig_register_instance()`, `crypto_grab_sig()`, and `sig_prepare_alg()`; default ops `sig_default_sign()`, `sig_default_verify()`, and `sig_default_set_key()` return `-ENOSYS`, while `sig_default_size()` derives byte size from `key_size`.
- Dependencies/integration: built on `<crypto/internal/sig.h>` and crypto core algorithm/type infrastructure; procfs/netlink hooks only report the type string `"sig"`, so most behavior is delegated to per-algorithm callbacks.
- Risks/study notes: `set_pub_key` and `key_size` are mandatory, while `sign`, `verify`, `set_priv_key`, `max_size`, and `digest_size` may default; this means incomplete algorithms can register yet fail at runtime with `-ENOSYS`, so review callers for capability assumptions.
