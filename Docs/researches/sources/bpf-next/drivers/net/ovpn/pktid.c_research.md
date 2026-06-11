# Research: sources/bpf-next/drivers/net/ovpn/pktid.c

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/ovpn/pktid.c`
**Purpose:** packet-ID transmit init and replay-window receive validation. **Important symbols/config:** `ovpn_pktid_xmit_init()` seeds TX sequence at `1`; `ovpn_pktid_recv()` maintains a sliding bitmap window keyed by `(pkt_id, pkt_time)`, handles forward jumps, bounded backtracks, and time rollback rejection. **Dependencies/integration:** used by crypto/protocol receive paths for anti-replay. **Risks/study notes:** time rollback returns `-ETIME`; `pkt_id == 0` is invalid; backtrack acceptance expires after `PKTID_RECV_EXPIRE`, so behavior depends on jiffies progression.
