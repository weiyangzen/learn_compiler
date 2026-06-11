# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_vec.h

Source group: `group-002392-d5ff1b573a81`
Grouped report: `Docs/researches/groups/group-002392-d5ff1b573a81_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_vec.h`
- Purpose: public declarations for vector/NAPI/IRQ helpers.
- Important symbols/config: exported ISR, allocation/lifecycle, affinity-mask, TC-validation, and software-stat APIs.
- Dependencies/integration: ties together NIC, ring, and hardware layers.
- Risks/study notes: the concrete `struct aq_vec_s` is intentionally private to the C file, so external code interacts only through helper functions.
