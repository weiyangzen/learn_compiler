# Research: sources/bpf-next/lib/crypto/hash_info.c

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/hash_info.c`
- Purpose: registry arrays mapping kernel `hash_algo` enum values to names and digest sizes.
- Important symbols/config: exported `hash_algo_name[]` and `hash_digest_size[]`.
- Dependencies/integration: depends on enum ordering and digest-size macros from `<crypto/hash_info.h>`.
- Risks/study notes: correctness is entirely index coupling with `HASH_ALGO_*`; additions require synchronized updates or callers will see null names or wrong sizes.
