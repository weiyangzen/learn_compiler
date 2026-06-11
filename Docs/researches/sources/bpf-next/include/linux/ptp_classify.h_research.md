# Research: sources/bpf-next/include/linux/ptp_classify.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/ptp_classify.h`
Purpose: PTP packet classification/parsing/update helpers for networking timestamping. Important symbols are class bitmasks, ports/message-type constants, `struct ptp_header`, `ptp_classify_raw()`, `ptp_parse_header()`, `ptp_get_msgtype()`, checksum-adjusting `ptp_header_update_correction()`, and `ptp_msg_is_sync()`, all stubbed out when `CONFIG_NET_PTP_CLASSIFY` is off. Integration spans skb parsing, UDP/IP/L2 encapsulations, and checksum maintenance; risks are header-offset assumptions, configuration stubs, and subtle checksum/correction-field updates on one-step hardware paths.
