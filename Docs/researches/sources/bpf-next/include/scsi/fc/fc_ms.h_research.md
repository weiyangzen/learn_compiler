# Research: sources/bpf-next/include/scsi/fc/fc_ms.h

Source group: `group-003844-b870df8b1ad6`
Grouped report: `Docs/researches/groups/group-003844-b870df8b1ad6_research.md`

## `sources/bpf-next/include/scsi/fc/fc_ms.h`
- Purpose: management-service / FDMI protocol definitions for registering and querying HBA and port attributes.
- Important symbols: FDMI request enum `fc_fdmi_req`, HBA and port attribute-type enums, fixed attribute lengths, and packed request payload structs such as `fc_fdmi_rhba`, `fc_fdmi_rpa`, and `fc_fdmi_dhba`.
- Dependencies/integration: included by libfc alongside other FC services headers.
- Risks: request payloads use variable-length packed attribute arrays (`fs_fdmi_attrs`, `fc_fdmi_attr_entry`), so producers/consumers must honor lengths exactly.
- Study notes: this header is best read as a catalog of FDMI attribute IDs and expected payload sizes for registration flows.
