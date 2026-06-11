# Research: sources/bpf-next/include/linux/soc/actions/owl-sps.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/actions/owl-sps.h`
- Purpose: minimal API for Actions Semi Owl SPS power-gating control.
- Important symbols: single function `owl_sps_set_pg(void __iomem *base, u32 pwr_mask, u32 ack_mask, bool enable)`.
- Dependencies/integration: expects an MMIO base plus separate power-request and acknowledgment masks; intended for SoC power-domain or reset code.
- Risks/study notes: all semantics are in the implementation, so callers must know correct register layout and polling behavior externally.
