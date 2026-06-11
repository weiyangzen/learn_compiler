# Research: sources/bpf-next/include/trace/events/habanalabs.h

Source group: `group-003856-631ec989a133`
Grouped report: `Docs/researches/groups/group-003856-631ec989a133_research.md`

## `sources/bpf-next/include/trace/events/habanalabs.h`
- Purpose: HabanaLabs accelerator tracepoints for MMU map/unmap, DMA alloc/free, DMA map/unmap, firmware/protocol command flow, and register/ELBI accesses.
- Important symbols/config: reusable templates `habanalabs_mmu_template`, `*_dma_alloc_template`, `*_dma_map_template`, `*_comms_template`, `*_reg_access_template`; device identity is captured via `dev_name(dev)`.
- Dependencies/integration: tied to Habana driver internals but uses generic `struct device` and DMA direction types; useful for correlating host-visible memory management with device command traffic.
- Risks/study notes: callers pass `const char *caller`/`op_str` pointers directly into trace entries, so their string lifetime must be static or otherwise safe; size fields are printed as 32-bit hex even when sourced from `size_t`. Study memory-management traces separately from command/register traces.
