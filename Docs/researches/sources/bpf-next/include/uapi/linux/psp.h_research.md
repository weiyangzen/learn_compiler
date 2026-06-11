# Research: sources/bpf-next/include/uapi/linux/psp.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/psp.h`
- Purpose/integration: auto-generated generic-netlink UAPI for a `psp` networking family, not related to AMD PSP despite the name overlap.
- Key symbols/deps: generated from `Documentation/netlink/specs/psp.yaml`; defines family name/version, version enum, device/association/key/stats attribute enums, command enums, and multicast group names.
- Risks/study notes: as YNL-generated UAPI, enum numbering is the contract; there are no structs here, so serialization is entirely netlink-attribute based.
