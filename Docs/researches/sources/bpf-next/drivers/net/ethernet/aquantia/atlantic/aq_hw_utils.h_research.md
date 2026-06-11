# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_hw_utils.h

Source group: `group-002391-d1e1b7b8a7c6`
Grouped report: `Docs/researches/groups/group-002391-d1e1b7b8a7c6_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_hw_utils.h`
- Purpose: declarations and tiny utility macros for the shared HW helper layer.
- Important symbols: prototypes for register helpers; `AQ_HW_SLEEP(_US_)`; `aq_pr_err`/`aq_pr_trace`.
- Dependencies/integration: included by common/hardware code across the Atlantic subtree.
- Risks/study notes: `AQ_HW_SLEEP(_US_)` expands to `mdelay(_US_)`, so the macro name suggests microseconds while the implementation delays in milliseconds.
