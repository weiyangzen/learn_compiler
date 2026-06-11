# Research: sources/bpf-next/drivers/gpu/drm/amd/include/cik_structs.h

Source group: `group-001572-7c242f0605bc`
Grouped report: `Docs/researches/groups/group-001572-7c242f0605bc_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/cik_structs.h`
- Purpose: raw hardware-facing structure layouts for CIK-era queue/context state.
- Important symbols/configuration: `struct cik_mqd` is the large compute MQD layout with compute program state, user-data registers, HQD state, pointers, and doorbell IDs. `struct cik_sdma_rlc_registers` mirrors SDMA RLC register state, mostly as a dense register image with many reserved slots.
- Dependencies/integration role: no visible includes beyond the guard; these structs are meant to match what firmware/hardware expects in memory or what low-level code snapshots/restores around queue setup.
- Risks: field order is the interface. There are many reserved words, so accidental edits can shift everything. The comment on `reserved_126,127` in `cik_sdma_rlc_registers` shows at least part of the reserved area is already repurposed by the driver, which makes “reserved” semantically unsafe to ignore.
- Study notes: read these as register dumps rather than business objects. The quickest way to understand them is to map field names to CP/HQD and SDMA register names, then see where the driver fills or restores these images.
