# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/trans.h

Source group: `group-002849-825c475b14aa`
Grouped report: `Docs/researches/groups/group-002849-825c475b14aa_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/trans.h`
- Purpose: transport-layer state definitions and public entry points for control packet handling.
- Important symbols: `QTNF_MAX_CMD_BUF_SIZE`, `QTNF_DEF_CMD_HROOM`, `struct qtnf_cmd_ctl_node`, `struct qtnf_qlink_transport`.
- Dependencies: completions, SKB queues, and QLINK headers.
- Integration role: shared declaration layer between bus/core code and `trans.c`.
- Risks: `qtnf_trans_send_next_cmd` is declared here but not shown in this subset; its contract is therefore opaque from the prompt.
- Study notes: the structure layout makes the single-command design explicit: one `resp_skb`, one sequence counter, one wait flag.
