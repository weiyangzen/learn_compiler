# Research: sources/bpf-next/net/xfrm/xfrm_sysctl.c

Source group: `group-004160-bfe880b87d41`
Grouped report: `Docs/researches/groups/group-004160-bfe880b87d41_research.md`

## `sources/bpf-next/net/xfrm/xfrm_sysctl.c`
- Purpose: initializes and registers per-net XFRM sysctls.
- Important symbols: `__xfrm_sysctl_init()` sets defaults; `xfrm_sysctl_init()` duplicates the table, binds per-net storage, and registers under `net/core`; `xfrm_sysctl_fini()` unregisters and frees the copied table.
- Important configuration: exported knobs are `xfrm_aevent_etime`, `xfrm_aevent_rseqth`, `xfrm_larval_drop`, and `xfrm_acq_expires`. Non-initial user namespaces get `table_size = 0`, effectively hiding the sysctls from unprivileged containers while still initializing backing values.
- Dependencies/integration: values feed replay/AE notification timing, larval-SA behavior, and acquire expiration handling in the broader XFRM state/policy code.
- Risks: teardown assumes `net->xfrm.sysctl_hdr` is valid in the registered path. Visibility restriction via `table_size = 0` is intentional but subtle; the sysctl backing values still exist even when no entries are exposed.
- Study notes: use this file to map runtime tunables back to behavior in `xfrm_policy.c` and `xfrm_state.c`, especially `sysctl_larval_drop` and `sysctl_acq_expires`.
