# Research: sources/bpf-next/security/ipe/fs.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/ipe/fs.c`
- Purpose: creates top-level `securityfs` control nodes for IPE and implements writes/reads for `success_audit`, `enforce`, and `new_policy`.
- Important symbols: `setaudit()/getaudit()`, `setenforce()/getenforce()`, `new_policy()`, `ipe_init_securityfs()`, globals `root` and `policy_root`.
- Dependencies/config: requires `securityfs`, `CAP_MAC_ADMIN`, policy creation helpers, and audit functions.
- Integration role: runtime control plane for enabling permissive mode, success auditing, and deploying new policies.
- Risks/study notes: `new_policy()` treats uploaded content as plaintext by calling `ipe_new_policy(NULL, 0, copy, len)`, so signed-vs-unsigned interpretation depends on `ipe_new_policy()` semantics; failures audit `ERR_PTR(rc)` rather than partial objects.
