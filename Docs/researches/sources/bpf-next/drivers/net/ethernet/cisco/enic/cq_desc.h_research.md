# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/cq_desc.h

Source group: `group-002441-33bb8b2ca13a`
Grouped report: `Docs/researches/groups/group-002441-33bb8b2ca13a_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/cq_desc.h`
- Purpose: base completion-queue descriptor ABI for Cisco vNIC hardware.
- Important symbols: `enum cq_desc_types`, `struct cq_desc` (16-byte generic CQ entry), and bit masks for descriptor type, color, queue number, and completed index extraction.
- Dependencies: included by `cq_enet_desc.h` and, indirectly, RX/TX CQ service code elsewhere in the ENIC tree.
- Integration role: defines the raw on-device completion format that higher-level queue code decodes.
- Risks/study notes: `type_specfic` is a raw byte array; consumers must cast according to CQ type and entry size, so type/size mismatches are a primary correctness hazard.
