# Research: sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_ah.h

Source group: `group-002003-ea9d4fa4ae75`
Grouped report: `Docs/researches/groups/group-002003-ea9d4fa4ae75_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_ah.h`
- Purpose: AH-specific constants and function declarations for `ocrdma`.
- Important symbols: AH ID and userspace-encoding masks/shifts (`OCRDMA_AH_ID_MASK`, VLAN-valid and L3-type bit positions), prototypes for create/destroy/query/process_mad.
- Dependencies: consumers need matching interpretation of AH table entries written in `ocrdma_create_ah()`.
- Integration role: lightweight public interface between AH code and other `ocrdma` compilation units.
- Risks: bitfield constants encode userspace-visible packed metadata; any mismatch with readers would break AH lookup semantics.
- Study notes: `OCRDMA_AH_L3_TYPE_SHIFT` at bit 29 leaves the high bits of a 32-bit exported value for metadata rather than pure AH ID.
