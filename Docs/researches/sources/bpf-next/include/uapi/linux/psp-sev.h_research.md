# Research: sources/bpf-next/include/uapi/linux/psp-sev.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/psp-sev.h`
- Purpose/integration: platform-management ioctl ABI for AMD SEV/SNP firmware commands.
- Key symbols/deps: depends on `linux/types.h`; defines command enum, extensive `sev_ret_code` firmware statuses, many packed parameter structs for status/cert export/ID/SNP config/VLEK load, and the generic envelope `struct sev_issue_cmd` used with `SEV_ISSUE_CMD`.
- Risks/study notes: the interface is intentionally generic, with `cmd` selecting the payload layout behind `data`; many fields are userspace pointers encoded as integers (`address`), so exact struct packing and 64-bit pointer handling are essential; deprecated `SEV_GET_ID` is still present.
