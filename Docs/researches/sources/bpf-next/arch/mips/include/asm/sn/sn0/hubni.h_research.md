# Research: sources/bpf-next/arch/mips/include/asm/sn/sn0/hubni.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sn/sn0/hubni.h`
- Purpose: SN0 hub network-interface register definitions, routing-table formats, vector PIO controls, aging controls, and LLP error fields.
- Important symbols: `NI_STATUS_REV_ID` fields (`NSRI_*`), vector PIO types/status, age-control fields, port-parameter/error masks, routing-table sizes, and `get_region_shift()`.
- Integration: used by routing setup, inter-node transport, error handling, and any code that needs node-ID or link-status information from the hub NI block.
- Risks/study notes: comments stress these registers were subject to change pre-tapeout, which explains the heavy bitfield macro style. `get_region_shift()` derives addressing mode dynamically from hardware state.
