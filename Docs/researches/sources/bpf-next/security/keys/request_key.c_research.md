# Research: sources/bpf-next/security/keys/request_key.c

Source group: `group-004197-9e1b14e31595`
Grouped report: `Docs/researches/groups/group-004197-9e1b14e31595_research.md`

## `sources/bpf-next/security/keys/request_key.c`
- Purpose: request-key machinery for cache lookup, under-construction key creation, userspace upcalls, and completion waiting.
- Important symbols/config: `key_negative_timeout`, optional `CONFIG_KEYS_REQUEST_CACHE`, `complete_request_key()`, `call_sbin_request_key()`, `construct_get_dest_keyring()`, `construct_alloc_key()`, `request_key_and_link()`, `wait_for_key_construction()`, `request_key_tag()`, `request_key_rcu()`.
- Dependencies: request-key auth keys, process keyring search paths, usermode helper infrastructure, key construction mutexes, destination keyring permissions, and key type optional `request_key` actor override.
- Integration role: this is the miss path behind `request_key()` syscalls and in-kernel key requests; it coordinates cache lookup, temporary authorization, userspace policy, and final instantiation or negation.
- Risks: concurrent requesters are deduplicated through `construct_alloc_key()`, returning `-EINPROGRESS` internally; default destination keyring selection has several fallthrough cases and a permission-skipping exception for requestor keyrings; userspace helper success is judged partly by resulting key state, not just process exit status.
- Study notes: the main control flow is search, optional link, or construct-and-upcall; compare `request_key_and_link()` with `request_key_rcu()` to see what is intentionally unavailable in non-sleepable contexts.
