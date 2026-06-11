# Research: sources/bpf-next/include/net/rstreason.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/rstreason.h`
- Purpose: canonical enumeration of socket reset reasons plus mapping from skb drop reasons to reset reasons.
- Important symbols: `DEFINE_RST_REASON` macro list, `enum sk_rst_reason`, `sk_rst_convert_drop_reason`.
- Dependencies: drop-reason core and MPTCP UAPI.
- Integration role: provides a shared reason vocabulary for TCP/MPTCP reset generation, metrics, tracing, or diagnostics.
- Risks/study notes: enum ordering intentionally mirrors both skb drop reasons and fixed MPTCP RFC-defined reset codes; conversion helper only maps a subset of drop reasons and falls back to `NOT_SPECIFIED` otherwise.
