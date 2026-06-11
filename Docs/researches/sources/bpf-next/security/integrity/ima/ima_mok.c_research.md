# Research: sources/bpf-next/security/integrity/ima/ima_mok.c

Source group: `group-004195-fc0b389122d2`
Grouped report: `Docs/researches/groups/group-004195-fc0b389122d2_research.md`

## `sources/bpf-next/security/integrity/ima/ima_mok.c`
- Allocates the experimental IMA blacklist keyring at device init time.
- `ima_mok_init()` builds `.ima_blacklist` with a `restrict_link_by_builtin_trusted` restriction and stores the global pointer `ima_blacklist_keyring`.
- Integration role: when `CONFIG_IMA_BLACKLIST_KEYRING` is enabled, appraisal/blacklist logic can reject revoked IMA keys before consulting other keyrings.
- Risk/study note: failure paths call `panic()`, so this is intentionally non-optional once configured.
