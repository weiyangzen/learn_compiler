# Research: sources/bcc/tools/tcpdrop.py

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/tcpdrop.py`
- Purpose: traces TCP packet drops in the kernel, including socket state, TCP flags, stack trace, and drop reason where available.
- Important symbols: `__trace_tcp_drop()` normalizes both kprobe (`tcp_drop`) and `skb:kfree_skb` tracepoint paths; `stack_traces` map; large Python `drop_reasons` table decodes numeric reasons.
- Dependencies/config: BCC stack-trace support, optional IPv4/IPv6 filters, optional netns filter by inode or by another process’s netns.
- Integration role: lower-level TCP failure diagnosis tool connecting drop sites to kernel stack context.
- Risks/study notes: if `tcp_drop()` is unavailable it falls back to `skb:kfree_skb`, but only when the tracepoint exposes `reason`; IPv6 address reporting comes from the socket rather than parsing an IPv6 header out of the skb; stack capture is relatively expensive.
