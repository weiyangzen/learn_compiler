# Research: sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_classifier.c

Source group: `group-002667-a5862975ae1d`
Grouped report: `Docs/researches/groups/group-002667-a5862975ae1d_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_classifier.c`
- Purpose: programs ICSSG MII-RT classifier/filter tables for default RX policy, multicast filtering, promiscuous mode, SAV checks, and HSR/PRP PTP frame classification.
- Important symbols: FT1 helpers for destination-address filtering, FT3 helpers for HSR/PRP EtherType detection, RX classifier gate/OR/AND programming, and exported setup routines like `icssg_class_default()` and `icssg_ft3_hsr_configurations()`.
- Configuration: slice-specific register offsets live in `offs[]`; FT1 has 8 slots, FT3 has 16 slots, and SR1 mode uses `ICSSG_NUM_CLASSIFIERS_IN_USE` classifiers.
- Dependencies: regmap, Ethernet address helpers, and `icssg_prueth.h` for PRUETH/HSR-PRP mode definitions.
- Integration role: common classifier programming layer used by ICSSG Ethernet driver setup paths to push MAC/multicast/filter policy into firmware-visible hardware tables.
- Risks: programming is heavily table/offset driven and easy to misconfigure; multicast handling has only 8 FT1 slots and falls back to all-multicast when exhausted; some functions assume SR1-specific classifier topology.
- Study notes: the main model is “FT1/FT3 produce match bits, RX_CLASS consumes them through OR/AND selectors, gates decide forwarding/bypass.”
