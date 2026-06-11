# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/bpf/main.c

Source group: `group-002602-fbda7b1666dd`
Grouped report: `Docs/researches/groups/group-002602-fbda7b1666dd_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/bpf/main.c`
- Purpose: registers the NFP eBPF app, parses firmware capability TLVs, manages per-vNIC BPF state, and connects TC/XDP control paths to the offload backend.
- Important symbols/flow:
  - Capability gating: `nfp_net_ebpf_capable()` checks firmware control bit, discovered ABI version, and per-vNIC ABI register.
  - Offload entry points: `nfp_bpf_xdp_offload()`, `nfp_bpf_setup_tc()`, `nfp_bpf_check_mtu()`.
  - Capability parsing: `nfp_bpf_parse_capabilities()` walks `_abi_bpf_capabilities` TLVs and dispatches to parsers for helpers, maps, adjust-head/tail, ABI version, queue select, and multi-entry cmsg.
  - App lifecycle: `nfp_bpf_init()`, `nfp_bpf_start()`, `nfp_bpf_clean()`, plus netdev register/unregister hooks for `bpf_offload_dev`.
  - Exported app descriptor: `app_bpf`.
- Dependencies: NFP runtime symbol mapping, `struct nfp_app_bpf`, control-message MTU helpers from `cmsg.c`, offload backend in `offload.c`, Linux TC/XDP/BPF offload APIs.
- Integration role: top-level glue. It decides whether firmware supports offload, sizes the control channel, instantiates the BPF offload device, and routes incoming control messages/events.
- Risks:
  - ABI version parsing is strict; unsupported versions disable BPF capability.
  - `adjust_head` support is intentionally disabled if min/max do not fit immediate encoding assumptions used by the JIT.
  - TC block support is limited to chain 0, `ETH_P_ALL`, and direct-action classifiers without legacy actions.
- Study notes: capability TLVs drive most feature flags in the rest of the subsystem; understanding these parsers clarifies why later verifier/JIT checks exist.
