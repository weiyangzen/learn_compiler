# Research: sources/bpf-next/security/ipe/digest.h

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/ipe/digest.h`
- Purpose: digest value type and helper declarations for IPE.
- Important symbols: `struct digest_info { alg, digest, digest_len }` and APIs for parse/free/audit/eval.
- Dependencies/config: includes audit and `policy.h`.
- Integration role: common value object for dm-verity/fs-verity policy properties and runtime integrity blobs.
- Risks/study notes: members are `const` pointers, but ownership is actually managed manually by `ipe_digest_free()`; callers must understand the allocation convention.
