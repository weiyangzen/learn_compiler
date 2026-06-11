# Research: sources/bpf-next/include/crypto/cast_common.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/cast_common.h`
Purpose: declarations for shared CAST S-box tables. Key symbols/config: `cast_s1` through `cast_s4`. Dependencies/integration: consumed by CAST5/CAST6 implementations. Risks/study notes: no sizes are restated here; callers assume 256-entry `u32` tables.
