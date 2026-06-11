# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_factory.c

Source group: `group-001434-2ae637f323b3`
Grouped report: `Docs/researches/groups/group-001434-2ae637f323b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_factory.c`
- Purpose: constructs the `link_service` function table and creates/destroys `dc_link` objects for both physical and DPIA endpoints.
- Important symbols: `link_create_link_service`, `link_destroy_link_service`, `construct_link_service_*` groups, `construct_phy`, `construct_dpia`, `link_create`, and `link_destroy`.
- Dependencies: binds together detection, DPMS, DDC, capability, PHY, IRQ, panel-control, replay, CTS, and trace modules; also depends on BIOS tables, GPIO services, resource-pool factories, and connector/encoder metadata.
- Integration role: this file is the composition root for the link subsystem. It turns many standalone modules into one service object and initializes per-link runtime state from BIOS/hardware discovery.
- Risks: `construct_phy` is long and imperative, with many failure labels and stateful allocations. Resource tracking for encoders, HPD IRQ sources, and panel controllers must stay synchronized with creation/destruction logic.
- Study notes: read the service-construction section separately from the link-object construction section. The former explains subsystem boundaries; the latter explains how connector type, encoder type, and endpoint type shape `dc_link`.
