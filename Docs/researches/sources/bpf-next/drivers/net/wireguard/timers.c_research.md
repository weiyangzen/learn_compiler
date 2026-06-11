# Research: sources/bpf-next/drivers/net/wireguard/timers.c

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireguard/timers.c`
Purpose: peer timer state machine for retransmits, keepalives, session expiry cleanup, and persistent keepalive scheduling. Important symbols: timer callbacks, `wg_timers_*` event APIs, queued zero-key work.
Dependencies/integration: invoked by send/receive and peer teardown; manipulates handshake retry logic, staged packet purge, endpoint source clearing, and key material clearing. Risks/study notes: policy is encoded here rather than crypto code; timers only arm when device is running and peer is live.
