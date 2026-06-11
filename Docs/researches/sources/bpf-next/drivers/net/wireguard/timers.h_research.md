# Research: sources/bpf-next/drivers/net/wireguard/timers.h

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireguard/timers.h`
Purpose: timer API declarations and `wg_birthdate_has_expired()` helper. Integration role: common timing predicate used by send, receive, timers, and handshake retry logic.
Study notes: helper uses signed comparison against coarse boottime to tolerate wrap semantics.
