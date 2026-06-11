# Research: sources/bpf-next/include/trace/events/fsverity.h

Source group: `group-003856-631ec989a133`
Grouped report: `Docs/researches/groups/group-003856-631ec989a133_research.md`

## `sources/bpf-next/include/trace/events/fsverity.h`
- Purpose: tracepoints for fs-verity enablement and runtime Merkle-tree verification activity.
- Important symbols/config: `fsverity_enable`, `fsverity_tree_done`, `fsverity_verify_data_block`, `fsverity_merkle_hit`, `fsverity_verify_merkle_block`; `fsverity_tree_done` emits dynamic arrays for root hash and file digest.
- Dependencies/integration: depends on fs-verity internal structs `merkle_tree_params` and `fsverity_info`; integrates with file-size and Merkle-tree construction/verification flow.
- Risks/study notes: trace surface exposes cryptographic material sizes and digests directly, so tooling may rely on exact hex formatting; good for separating build-time tree generation from read-time verification hits. Study enable/build versus verification-hit paths independently.
