# Research: sources/bpf-next/include/linux/nvme-fc.h

Source group: `group-003793-afbbbfa5b306`
Grouped report: `Docs/researches/groups/group-003793-afbbbfa5b306_research.md`

## `sources/bpf-next/include/linux/nvme-fc.h`
- Purpose: protocol structure/constant definitions for FC-NVME-2 framing, link services, descriptors, and transport addressing.
- Important symbols/config: command IU flags/categories, ERSP/SR IUs, LS command/descriptor enums, descriptor structs for create-association/create-connection/disconnect flows, rejection reason/explanation enums, `fcnvme_lsdesc_len()`, timeout constants, and FC transport-address string length macros.
- Dependencies/integration: depends on FC FS uapi types and `struct nvme_command`; used by both host and target FC transport code and LLDDs to build/parse wire-format payloads.
- Risks/study notes: many structs are wire-format/packed-by-layout sensitive; minimum-length macros for association requests are important for validation of variable payloads.
