# Research: sources/bpf-next/security/ipe/digest.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/ipe/digest.c`
- Purpose: digest parsing/comparison/auditing helpers for IPE property values.
- Important symbols: `ipe_digest_parse()` parses `<alg>:<hex>` strings into `struct digest_info`; `ipe_digest_eval()` compares algorithm, length, and bytes; `ipe_digest_free()`; `ipe_digest_audit()`.
- Dependencies/config: uses `hex2bin`, audit logging, and the `digest_info` shape from `digest.h`.
- Integration role: shared utility for policy parser, evaluator, and audit formatter.
- Risks/study notes: parser does not validate algorithm name against kernel hash registry here; odd-length hex is accepted via `(len + 1)/2` sizing and then left to `hex2bin()` behavior.
