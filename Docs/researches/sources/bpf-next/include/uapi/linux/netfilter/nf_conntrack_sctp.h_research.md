# Research: sources/bpf-next/include/uapi/linux/netfilter/nf_conntrack_sctp.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/nf_conntrack_sctp.h`
- Purpose: Exposes SCTP conntrack state machine values.
- Important symbols/deps: Includes tuple-common header; defines `enum sctp_conntrack` from `NONE` to shutdown/heartbeat states and `MAX`.
- Integration/risk/study notes: State names mirror SCTP handshake/lifecycle, but one value is marked “no longer used”; userspace consumers should not assume every enum state is actively emitted.
