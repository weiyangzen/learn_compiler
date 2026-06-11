# Research: sources/bpf-next/drivers/net/ipa/data/ipa_data-v5.5.c

Source group: `group-002684-a127a9f383eb`
Grouped report: `Docs/researches/groups/group-002684-a127a9f383eb_research.md`

## `sources/bpf-next/drivers/net/ipa/data/ipa_data-v5.5.c`
- Purpose: IPA v5.5 configuration block, close to v5.0 in topology but with updated offsets/QSB tuning, exported as `ipa_data_v5_5`.
- Important symbols/configuration: Source groups mirror v5.0 (`UL`, `DL`, `URLLC`, `U_RX_QC`), destination groups include several unused slots plus `UC` and `DRB_IP`; QSB sets unlimited writes but bounded reads; memory layout largely matches v5.x with AP filter regions interleaved into stats/tethering space.
- Dependencies/integration: Generic IPA/GSI setup consumes `ipa_data_v5_5`; the v5 register model in `gsi_reg.c`/`gsi.c` is expected for event-ring indexing and channel programming.
- Risks: Multiple `UNUSED_*` groups make index stability critical; QSB semantics again rely on hardware interpretation of zero; memory offsets differ subtly from v5.0/v5.2, so copying command/table offsets across versions would be unsafe.
- Study notes: v5.5 reads like a tuned derivative of v5.0: same route count and endpoint roles, nearly same resource tables, but changed QSB policy and slightly reshuffled local-memory regions.
