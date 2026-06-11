# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/testmode_i.h

Source group: `group-002725-f57661aae9f0`
Grouped report: `Docs/researches/groups/group-002725-f57661aae9f0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/testmode_i.h`
- Purpose: internal UAPI-like constants for ath10k testmode.
- Important symbols: version constants, data-length limits, `enum ath10k_tm_attr`, and `enum ath10k_tm_cmd`.
- Configuration: `ATH10K_TM_CMD_TLV` intentionally aliases `ATH10K_TM_CMD_GET_VERSION`; callers must inspect attribute presence to distinguish them.
- Dependencies: none beyond standard macros.
- Integration role: shared contract between netlink parsing and userspace test tooling.
- Risks/study notes: the command alias is non-obvious and easy to mishandle in alternative parsers or documentation.
