# Research: sources/bpf-next/drivers/net/ipa/ipa_reg.h

Source group: `group-002685-3c7c12c5eebb`
Grouped report: `Docs/researches/groups/group-002685-3c7c12c5eebb_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_reg.h`
- Master register/field taxonomy for the IPA block, including register IDs, field IDs, and enum values used when programming hardware.
- Important symbols: `enum ipa_reg_id` spans common, endpoint, interrupt, timing, resource, and version-specific cache/hash registers; many companion enums define field identities and semantic enum values such as `ipa_cs_offload_en`, `ipa_nat_type`, `ipa_aggr_en`, `ipa_aggr_type`, `ipa_seq_type`, and `ipa_irq_id`.
- Study notes: comments are essential because the same register name often changes semantics or field presence across IPA versions; this header is the ABI surface between driver logic and register tables in the unseen `ipa_regs_v*` definitions.
