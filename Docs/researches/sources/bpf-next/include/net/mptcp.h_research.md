# Research: sources/bpf-next/include/net/mptcp.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/mptcp.h`
Purpose: main public/internal definitions for Multipath TCP option state, schedulers, path managers, and skb extensions. Important symbols include `mptcp_ext`, `mptcp_out_options`, scheduler/PM ops structs, config-dependent helpers (`sk_is_mptcp`, option builders/parsers), skb extension move/copy/collapse helpers, IPv6 hooks, and BPF accessor. Dependencies are TCP/skbuff/types plus config guards; integration role is the interface layer between generic TCP code, MPTCP core, schedulers, PM implementations, and optional BPF. Risks/study notes: behavior changes heavily under `CONFIG_MPTCP`; the skb-extension helpers assume specific ownership/freeze semantics; reset-option access relies on skb ext presence rather than header parsing.
