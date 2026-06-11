# Research: sources/bpf-next/drivers/net/ethernet/sfc/tc_bindings.h

Source group: `group-002649-90fd07225ded`
Grouped report: `Docs/researches/groups/group-002649-90fd07225ded_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/tc_bindings.h`
- Purpose: public declarations for TC block binding/setup pieces, gated by `CONFIG_SFC_SRIOV`.
- Important symbols: declares `efx_tc_setup()`, `efx_tc_setup_block()`, `efx_tc_indr_setup_cb()`, `efx_tc_block_unbind()`, and `efx_tc_netdev_event()`.
- Dependencies: includes `net_driver.h`; only includes queue-disc types when SR-IOV support is enabled.
- Integration role: provides the feature boundary so non-SR-IOV builds compile with a stub `efx_tc_netdev_event()` returning `NOTIFY_DONE`.
- Risks: the header exposes only a partial stub in the `#else` branch; other users must also be SR-IOV-gated or they will miss prototypes.
- Study notes: this file shows that TC offload support here is treated as an SR-IOV-associated feature, not universally available for all `sfc` builds.
