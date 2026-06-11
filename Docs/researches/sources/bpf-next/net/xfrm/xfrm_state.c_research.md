# Research: sources/bpf-next/net/xfrm/xfrm_state.c

Source group: `group-004160-bfe880b87d41`
Grouped report: `Docs/researches/groups/group-004160-bfe880b87d41_research.md`

## `sources/bpf-next/net/xfrm/xfrm_state.c`
- Purpose: core SAD implementation for XFRM states/SAs. It manages state lifecycles, hashing, acquisition, update/delete/flush, KM interaction, replay timer hookup, AF/type registration, migration, and state lookup for both input and outbound policy resolution.
- Important symbols:
  `xfrm_state_find()` is the outbound resolver used by policy/template code.
  `xfrm_input_state_lookup()` and `xfrm_state_lookup()` are main inbound/general lookup helpers.
  `xfrm_state_add()/xfrm_state_update()/xfrm_state_delete()/xfrm_state_flush()` manage SAD contents.
  `__xfrm_init_state()/xfrm_init_state()` bind type/mode/replay handlers.
  KM-facing hooks include `km_query()`, `km_state_notify()`, `km_policy_notify()`, `xfrm_register_km()`.
- Data structures/configuration: per-net SAD is indexed four ways (`state_bydst`, `state_bysrc`, `state_byspi`, `state_byseq`) plus per-CPU input cache. Insert ordering is special-cased so packet-offload SAs stay at list heads. Mode/type tables are dynamically registered; IPv6 sub-policy sorting logic is only built with `CONFIG_XFRM_SUB_POLICY` and IPv6.
- Dependencies/integration: tightly coupled to `net->xfrm` bookkeeping, `xfrm_hash.h`, replay logic from `xfrm_replay.c`, policy resolution in `xfrm_policy.c`, offload hooks (`xfrm_dev_*`), security hooks, audit, netlink extack messages, module autoload for type/mode/offload providers, and per-net sysctl/statistics code.
- Integration role: this file is the SA backend that policy lookup ultimately consumes. It also mediates between kernel packet paths and user/KM control planes by creating ACQ placeholders, emitting acquire/expire/report/migrate notifications, and resolving registered transform types/modes.
- Risks: state lifetime is concurrency-heavy: RCU plus multiple hash tables plus GC workqueues plus timer callbacks. ACQ placeholder replacement and CPU-specific acquire paths are easy to get wrong. Hash resize uses seqcount/RCU and must preserve special ordering. Offload teardown has separate GC handling, so device refs and list membership are sensitive.
- Study notes: start with `xfrm_state_find()` and `xfrm_state_add()` to understand normal SA resolution and installation. Then read `__xfrm_init_state()` for mode/type binding, and `km_query()/xfrm_register_km()` for control-plane coupling.
