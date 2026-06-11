# Research: sources/bpf-next/net/smc/smc_hs_bpf.c

Source group: `group-004141-c6b5e113566b`
Grouped report: `Docs/researches/groups/group-004141-c6b5e113566b_research.md`

## `sources/bpf-next/net/smc/smc_hs_bpf.c`
Purpose: registers a BPF `struct_ops` control surface for SMC handshake customization.

Important symbols/config:
- Global registry: `smc_hs_ctrl_list` guarded by `smc_hs_ctrl_list_lock` and RCU.
- Registration helpers: `smc_hs_ctrl_reg`, `smc_hs_ctrl_unreg`, `smc_hs_ctrl_find_by_name`.
- Default stub ops: `__smc_bpf_hs_ctrl` with permissive `syn_option` and `synack_option`.
- `bpf_smc_hs_ctrl_ops` defines `struct_ops` hooks, verifier ops, and member initialization rules.

Dependencies/integration:
- Uses BPF verifier/BTF infrastructure, not the transport fast path directly.
- `smc_hs_ctrl_find_by_name` is the lookup interface other SMC handshake code would call under `rcu_read_lock()`.

Risks:
- Registration forbids BPF links (`link` must be `NULL`), so only direct struct_ops attachment is supported here.
- Validation is intentionally narrow: only `name` and `flags` are initialized from userspace in `init_member`.

Study notes:
- This file is mainly subsystem plumbing for future handshake policy injection, not handshake logic itself.
- RCU lifetime rules are explicit and important.
