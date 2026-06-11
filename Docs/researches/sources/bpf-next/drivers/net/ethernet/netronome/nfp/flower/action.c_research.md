# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/action.c

Source group: `group-002603-f7936d0db093`
Grouped report: `Docs/researches/groups/group-002603-f7936d0db093_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/action.c`
- Purpose: compiles kernel TC flower actions into NFP firmware action-list bytecode.
- Important symbols/configuration:
  - Local action builders for VLAN/MPLS push/pop/set, tunnel encap, pedit/set-field, output, meter, pre-LAG, pre-tunnel, geneve options.
  - Tunnel ABI constants intentionally do not reuse kernel `TUNNEL_*` values because kernel values are not FW-stable.
  - `NFP_FL_MAX_A_SIZ`, `NFP_FL_MAX_GENEVE_OPT_*`, opcode constants from `cmsg.h` constrain emitted action layout.
  - Final entry point: `nfp_flower_compile_action()`.
- Dependencies:
  - Heavy use of kernel TC flower action APIs, tunnel metadata APIs, routing lookups for default TTL, and NFP flower capability bits from `priv`.
  - Depends on LAG helpers, meter lookup, tunnel type helpers, and many action struct definitions from `cmsg.h`.
- Integration role:
  - Core translation layer from Linux rule semantics to firmware action ABI stored in `nfp_fl_payload->action_data` plus `meta.shortcut`.
  - Enforces firmware feature gates and rejects unsupported compositions with detailed extack messages.
- Risks:
  - Action ordering rules are subtle: pre-LAG and pre-tunnel must be first, only one tunnel output is allowed, checksum expectations must match emitted pedit behavior.
  - Pedit handling batches consecutive `FLOW_ACTION_MANGLE` entries into aggregated hardware set actions; callers changing ordering assumptions can break checksum/accounting logic.
  - Tunnel type inference for GRE depends on looking ahead to later redirect/mirred actions.
- Study notes:
  - `nfp_flower_loop_action()` is the dispatcher for supported action IDs.
  - `nfp_fl_commit_mangle()` explains how multiple software pedit operations collapse into fewer hardware actions and when checksum flags are auto-satisfied.
