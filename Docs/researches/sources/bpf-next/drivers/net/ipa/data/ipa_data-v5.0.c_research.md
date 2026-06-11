# Research: sources/bpf-next/drivers/net/ipa/data/ipa_data-v5.0.c

Source group: `group-002684-a127a9f383eb`
Grouped report: `Docs/researches/groups/group-002684-a127a9f383eb_research.md`

## `sources/bpf-next/drivers/net/ipa/data/ipa_data-v5.0.c`
- Purpose: IPA v5.0 platform data, exporting `ipa_data_v5_0` and introducing the v5-era resource and memory layout.
- Important symbols/configuration: New destination resource type `IPA_RESOURCE_TYPE_DST_ULSO_SEGMENTS`; split UL/DL source and destination groups plus `URLLC`, `U_RX_QC`, `QDSS`, `CV2X`, `DRB_IP`; QSB limits become effectively unlimited; `modem_route_count` increases to `11`; memory map starts with `IPA_MEM_UC_EVENT_RING` at offset `0x0000`.
- Dependencies/integration: This data drives newer GSI programming paths that treat event-ring index encoding differently for v5+; memory layout changes matter to immediate command setup (`ipa_cmd.c`) and IPA-local table/header programming.
- Risks: Many resource-group enum slots are defined but unused by the visible endpoint list; QSB values of zero mean special hardware semantics, not absent configuration; more endpoint and table space increases sensitivity to offset mistakes.
- Study notes: v5.0 is the main architectural jump in this subset: more modem routes, v5 memory placement, bigger AP filter route/stat blocks, and explicit ULSO capacity tracking.
