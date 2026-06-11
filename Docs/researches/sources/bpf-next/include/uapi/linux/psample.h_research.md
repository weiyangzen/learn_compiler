# Research: sources/bpf-next/include/uapi/linux/psample.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/psample.h`
- Purpose/integration: generic-netlink UAPI for packet sampling metadata and sample-group management.
- Key symbols/deps: defines attribute enums (`PSAMPLE_ATTR_*`), command enums (`PSAMPLE_CMD_*`), nested tunnel key attribute enums, and generic-netlink family names/version strings.
- Risks/study notes: there are no structs here; layout is netlink attribute driven, so enum numbering and documented value types in comments are the ABI; `PSAMPLE_ATTR_SAMPLE_RATE` semantics change when `PSAMPLE_ATTR_SAMPLE_PROBABILITY` is present.
