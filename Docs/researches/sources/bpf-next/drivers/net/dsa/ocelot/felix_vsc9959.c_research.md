# Research: sources/bpf-next/drivers/net/dsa/ocelot/felix_vsc9959.c

Source group: `group-002373-61ecee5b3fed`
Grouped report: `Docs/researches/groups/group-002373-61ecee5b3fed_research.md`

## `sources/bpf-next/drivers/net/dsa/ocelot/felix_vsc9959.c`
- Purpose: concrete PCI driver and hardware description for the VSC9959/Felix switch in NXP LS1028A, layered on the shared Felix library.
- Important symbols/configuration:
  - Large static hardware description tables:
    - register maps per target (`vsc9959_*_regmap`)
    - memory resources (`vsc9959_resources`)
    - register fields (`vsc9959_regfields`)
    - VCAP field layouts and properties (`vsc9959_vcap_*`, `vsc9959_vcap_props`)
    - port capability mask table (`vsc9959_port_modes`)
    - PTP capabilities (`vsc9959_ptp_caps`)
  - Reset and init flow: `vsc9959_reset()` performs soft reset, RAM init, then enables the core.
  - Internal MDIO/PCS path: `vsc9959_mdio_bus_alloc()` maps a separate ENETC MDIO block and creates Lynx PCS instances per active SerDes port.
  - QoS/TAS/CBS logic:
    - `vsc9959_qos_port_tas_set()` programs time-aware shaping.
    - `vsc9959_tas_guard_bands_update()` computes per-TC oversize limits/guard bands from schedule windows and link speed.
    - `vsc9959_qos_port_cbs_set()` programs CBS shapers.
  - PSFP support is implemented locally with stream, filter, and gate bookkeeping (`felix_stream*`, `vsc9959_psfp_*`).
  - `vsc9959_cut_through_fwd()` conditionally enables cut-through only when forwarding-domain link-speed constraints are safe.
- Dependencies:
  - PCI, ENETC MDIO, Lynx PCS, Ocelot core/VCAP/PTP/QoS helpers, tc gate/CBS APIs, DSA integration through `felix_register_switch()`.
- Integration role:
  - Exposes `felix_info_vsc9959` with all chip-specific data/callbacks.
  - `felix_pci_probe()` enables the PCI device, derives BAR base addresses, and registers the switch with initial tag protocol `DSA_TAG_PROTO_OCELOT`.
- Risks:
  - This file contains many hardware-specific magic layouts and limits; correctness depends on those tables exactly matching silicon.
  - TAS/guard-band logic is subtle and can alter frame-drop behavior by traffic class and speed.
  - PSFP code manages shared SFI/SGI resources with reference counts and list ordering; failure handling is nontrivial.
  - Some function-local statics in PSFP helpers (`static struct felix_stream_filter *sfi`) are unusual and worth scrutiny for reentrancy assumptions.
- Study notes:
  - The file is both a hardware database and a feature implementation layer; it is the best place to study VSC9959-specific capabilities beyond the generic Felix library.
  - `felix_info_vsc9959.ops` is the main hook surface consumed by `felix.c`.
