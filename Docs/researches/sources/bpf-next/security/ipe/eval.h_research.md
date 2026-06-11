# Research: sources/bpf-next/security/ipe/eval.h

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/ipe/eval.h`
- Purpose: shared evaluation-state definitions for IPE.
- Important symbols: `IPE_EVAL_CTX_INIT`, globals `ipe_active_policy`, `success_audit`, `enforce`; blob structs `ipe_superblock`, optional `ipe_bdev`, optional `ipe_inode`; `struct ipe_eval_ctx`; `enum ipe_match`.
- Dependencies/config: conditional members follow property configs, so blob sizes and context contents are build-dependent.
- Integration role: contract between hook collection, policy evaluator, and LSM blob allocation code.
- Risks/study notes: context fields are sparse by design; when a feature is compiled out, matching helpers fall back to false rather than “not applicable.”
