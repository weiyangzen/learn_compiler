# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/cik_int.h

Source group: `group-001367-c8fa83507eb0`
Grouped report: `Docs/researches/groups/group-001367-c8fa83507eb0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/cik_int.h`

- Purpose: CIK interrupt entry layout and source ID definitions.
- Important symbols: `struct cik_ih_ring_entry` exposes `source_id`, `data`, `ring_id`, and `reserved`; source IDs include `CIK_INTSRC_CP_END_OF_PIPE`, `CIK_INTSRC_CP_BAD_OPCODE`, `CIK_INTSRC_SDMA_TRAP`, `CIK_INTSRC_SQ_INTERRUPT_MSG`, `CIK_INTSRC_GFX_PAGE_INV_FAULT`, and `CIK_INTSRC_GFX_MEM_PROT_FAULT`.
- Dependencies: used by KFD interrupt code to reinterpret raw IH ring dwords.
- Integration role: this is the local ABI definition between generic interrupt-buffer storage and CIK-specific event decoding.
- Risks/study: ring entry field packing is assumed, not validated. Any mismatch with real IH layout would corrupt VMID/PASID/source decoding across the interrupt path.
