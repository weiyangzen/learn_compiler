# Research: sources/bpf-next/drivers/net/dsa/lantiq/lantiq_gswip_common.c

Source group: `group-002366-c80d3bd41f47`
Grouped report: `Docs/researches/groups/group-002366-c80d3bd41f47_research.md`

## `sources/bpf-next/drivers/net/dsa/lantiq/lantiq_gswip_common.c`
- Purpose: shared DSA implementation for GSWIP-like switches, covering setup, VLAN/FID modeling, FDB/MDB/STP, MDIO controller, phylink, stats, MTU, and switch registration.
- Important symbols:
  - `struct gswip_pce_table_entry` models the PCE table access ABI.
  - `gswip_pce_table_entry_read/write()` serialize PCE table access under `pce_table_lock`.
  - `gswip_add_single_port_br()` creates per-port standalone “bridges” in hardware to stop default LAN-to-LAN forwarding.
  - VLAN model: `gswip_vlan_active_create/remove`, `gswip_vlan_add/remove`, `gswip_port_commit_pvid()`.
  - FDB model: `gswip_port_fdb*()` programs `GSWIP_TABLE_MAC_BRIDGE`, with version-specific valid/static bit semantics.
  - `gswip_setup()` performs reset, disables DMA on all ports, loads parser microcode, enables VLAN-aware switching, flushes MAC table, and registers an MDIO bus.
- Dependencies/integration:
  - Consumes `gswip_hw_info` from the front-end for port topology, phylink caps, tag protocol, microcode, optional PCS hooks, and optional port setup.
  - Uses DSA bridge/VLAN/FDB APIs, phylink MAC ops, and regmap-backed switch/MMIO access.
- Risks:
  - Hardware bridge/VLAN model is materially different from Linux DSA; correctness depends on careful FID/VLAN slot bookkeeping in `priv->vlans[64]`.
  - `gswip_probe_common()` registers the DSA switch before validating CPU-port topology; failure path unregisters, but probe ordering is a little unusual.
  - PCE/BM table operations are synchronous and polled; timeout handling is present but many intermediate regmap writes are unchecked.
  - `gswip_port_fdb()` ignores `vid` directly and keys by bridge FID; this is intentional for this hardware model but easy to misread.
- Study notes:
  - This is the key behavioral file for both SoC GSWIP and GSW1xx.
  - The per-port standalone bridge trick is central to understanding why unbridged ports do not leak traffic.
  - Stats come from BM RAM rather than direct MAC registers.
