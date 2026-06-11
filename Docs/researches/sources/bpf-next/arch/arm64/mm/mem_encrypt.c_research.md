# Research: sources/bpf-next/arch/arm64/mm/mem_encrypt.c

Source group: `group-000743-32f37d6acb95`
Grouped report: `Docs/researches/groups/group-000743-32f37d6acb95_research.md`

## `sources/bpf-next/arch/arm64/mm/mem_encrypt.c`
- Purpose: minimal dispatcher for architecture memory encryption/decryption APIs, leaving platform-specific behavior to registered ops.
- Important symbols/config: `crypt_ops`, `arm64_mem_crypt_ops_register()`, `set_memory_encrypted()`, and `set_memory_decrypted()`.
- Dependencies/integration: depends on `struct arm64_mem_crypt_ops` from `asm/mem_encrypt.h`; other files such as `pageattr.c` provide actual implementations and register them.
- Risks/study notes: unregistered ops are treated as success-no-op, so callers must not assume encryption actually happened unless platform setup registered hooks. Only page-aligned addresses are accepted.
