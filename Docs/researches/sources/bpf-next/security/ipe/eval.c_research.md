# Research: sources/bpf-next/security/ipe/eval.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/ipe/eval.c`
- Purpose: builds evaluation context and runs policy matching for IPE events.
- Important symbols: global `ipe_active_policy`, `success_audit`, `enforce`; context builders `ipe_build_eval_ctx()` and helper builders for superblock/bdev/inode blobs; property evaluators `evaluate_*`; `ipe_evaluate_event()` selects matched rule, per-op default, or global default and audits the decision.
- Dependencies/config: deeply shaped by `CONFIG_IPE_PROP_DM_VERITY`, `CONFIG_IPE_PROP_DM_VERITY_SIGNATURE`, `CONFIG_IPE_PROP_FS_VERITY`, and `CONFIG_IPE_PROP_FS_VERITY_BUILTIN_SIG`; uses RCU, fs-verity APIs, and `hash_algo_name[]`/`hash_digest_size[]`.
- Integration role: policy engine invoked by LSM hooks.
- Risks/study notes: `fsverity_get_digest()` handling is non-obvious and worth double-checking because the current `if (!fsverity_get_digest(...)) return false;` depends on that API’s return convention; policy evaluation is first-match per rule list, then defaults.
