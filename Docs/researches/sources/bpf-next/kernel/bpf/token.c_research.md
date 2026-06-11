# Research: sources/bpf-next/kernel/bpf/token.c

Source group: `group-003906-cddbd45d4567`
Grouped report: `Docs/researches/groups/group-003906-cddbd45d4567_research.md`

## `sources/bpf-next/kernel/bpf/token.c`
- Purpose: implements BPF tokens: fd-backed delegated authority objects that restrict which BPF commands, map types, program types, and attach types can be exercised relative to a bpffs mount’s delegation policy.
- Important symbols/configuration: capability helper `bpf_token_capable()`; lifecycle `bpf_token_inc/put/get_from_fd`; creation `bpf_token_create()`; policy checks `bpf_token_allow_cmd/map_type/prog_type`; fd ops `bpf_token_fops`; info export `bpf_token_get_info_by_fd()`.
- Creation path: validates that the supplied fd points at the root of a bpffs superblock, checks access permissions and user-namespace alignment with the mount, requires `CAP_BPF` in that namespace, rejects `init_user_ns`, reads delegation masks from mount options, allocates a pseudo-file/inode-backed token, then applies LSM policy via `security_bpf_token_create()`.
- Dependencies/integration: used heavily from `syscall.c` to soften global capability checks into delegated per-token checks. Also depends on bpffs internals (`bpf_super_ops`, mount options), user namespaces, and LSM token hooks.
- Security model: token capability is “namespace capable plus LSM-allowed”; `CAP_SYS_ADMIN` can substitute for non-`CAP_SYS_ADMIN` checks via `bpf_ns_capable()`. Tokens only reduce scope if the underlying bpffs mount was configured with delegation masks.
- Risks: the semantics are subtle because authorization is the intersection of namespace caps, mount-scoped masks, and LSM decisions. `allowed_*` masks are all 64-bit, so the `BUILD_BUG_ON` assumptions tie ABI limits to bitset width.
- Study notes: this file is policy plumbing, not syscall entry logic. The key thing to track is how a token becomes attached to a loaded program/map creation path and then re-used in later capability checks.
