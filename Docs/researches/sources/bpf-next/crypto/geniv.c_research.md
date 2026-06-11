# Research: sources/bpf-next/crypto/geniv.c

Source group: `group-000972-f8757d00ae73`
Grouped report: `Docs/researches/groups/group-000972-f8757d00ae73_research.md`

## `sources/bpf-next/crypto/geniv.c`
- Purpose: shared helper code for AEAD IV-generator wrappers such as `seqiv`. It allocates template instances that wrap a child AEAD and forwards key/authsize operations.
- Important symbols: `aead_geniv_alloc()` grabs a child AEAD, validates `ivsize >= sizeof(u64)`, and fills generic instance metadata; `aead_init_geniv()` seeds `ctx->salt` using `crypto_stdrng_get_bytes()`, spawns the child AEAD, and sizes the request context as child reqsize plus an extra `aead_request`.
- Dependencies/integration: depends on internal geniv and RNG APIs plus AEAD spawn helpers. This is infrastructure code used by IV-generator templates defined elsewhere.
- Risks/study notes: it assumes child IV size large enough for generator metadata and leaves actual IV-generation policy to higher-level wrappers. When reading related code, track how `struct aead_geniv_ctx` is defined in headers not shown here.
