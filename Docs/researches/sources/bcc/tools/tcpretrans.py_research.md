# Research: sources/bcc/tools/tcpretrans.py

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/tcpretrans.py`
- Purpose: traces or counts TCP retransmissions, and optionally tail-loss probes.
- Important symbols: type constants `RETRANSMIT` and `TLP`; tracepoint path for `tcp:tcp_retransmit_skb`; kprobe path `trace_event()` for retransmits and optional `tcp_send_loss_probe`; count maps keyed by full flow.
- Dependencies/config: BCC `tcp` helpers for state strings, optional sequence-number output, family filters, count mode vs live event mode.
- Integration role: retransmission-focused network health tool with tracepoint-first design and kprobe fallback/extensions.
- Risks/study notes: tracepoint mode covers retransmits only; `-l` adds an extra kprobe for TLP attempts; count output is printed only on Ctrl-C and maps are never interval-flushed.
