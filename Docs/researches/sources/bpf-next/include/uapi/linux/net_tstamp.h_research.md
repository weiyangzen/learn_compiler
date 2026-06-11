# Research: sources/bpf-next/include/uapi/linux/net_tstamp.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/net_tstamp.h`
- Purpose: UAPI for network packet timestamping and transmit-time scheduling.
- Important symbols/deps: `SOF_TIMESTAMPING_*` flags and masks, `struct so_timestamping`, `struct hwtstamp_config`, enums for provider qualifier, hwtstamp flags, TX types, RX filters, `struct scm_ts_pktinfo`, `struct sock_txtime`, and `txtime_flags`.
- Integration/risk/study notes: Several flag spaces overlap conceptually but target different APIs (socket option, SIOCSHWTSTAMP, SCM cmsg, SO_TXTIME); comments are essential for understanding which flags request recording versus reporting; study mask macros and feature subsets such as `SOF_TIMESTAMPING_TX_RECORD_MASK`.
