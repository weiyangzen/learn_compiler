# Research: sources/bpf-next/include/uapi/linux/quota.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/quota.h`
- Purpose/integration: quota-control syscall/netlink ABI: quotactl commands, format IDs, quota info structs, validity flags, and warning netlink enums.
- Key symbols/deps: depends on `linux/types.h`; defines `QCMD`, `Q_*` commands, quota format IDs, `if_dqblk`, `if_nextdqblk`, `if_dqinfo`, flag bitmaps (`QIF_*`, `IIF_*`, `DQF_*`), and quota netlink command/attribute enums.
- Risks/study notes: user/kernel exchange mixes traditional quotactl numbers and newer netlink notifications; `QCMD` packing and per-field-validity masks are key to correct callers.
