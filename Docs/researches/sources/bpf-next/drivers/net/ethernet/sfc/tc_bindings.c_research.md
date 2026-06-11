# Research: sources/bpf-next/drivers/net/ethernet/sfc/tc_bindings.c

Source group: `group-002649-90fd07225ded`
Grouped report: `Docs/researches/groups/group-002649-90fd07225ded_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/tc_bindings.c`
- Purpose: TC entry/binding glue for the Solarflare/Xilinx/AMD `sfc` driver. It maps Linux `flow_block` / flower callbacks onto driver TC handlers and tracks active bindings in `efx->tc->block_list`.
- Important symbols: `struct efx_tc_block_binding` stores `efx`, optional representor `efv`, target `otherdev`, and `flow_block`. `efx_tc_setup()` is the `.ndo_setup_tc` entry point. `efx_tc_indr_setup_cb()` handles indirect blocks.
- Dependencies: relies on `efx_tc_flower()` from `tc.h`, indirect/unbind helpers from the TC flower framework, and `efx_tc_unregister_egdev()` from encap support for netdev unregister handling.
- Integration role: direct ingress binds use `efx_tc_setup_block()`, indirect binds use `flow_indr_block_cb_alloc()`, and netdevice events trigger egress-device cleanup on `NETDEV_UNREGISTER`.
- Risks: binding lookup is only by `otherdev`, so assumptions about uniqueness of device-to-block association matter. Unbind paths intentionally tolerate teardown races and may return `-ENOENT` for already-removed state.
- Study notes: the ingress/egress policy is strict. Indirect egress is only considered for OVS-like cases, then explicitly rejected for OVS master ports here; follow callers before assuming any supported topology.
