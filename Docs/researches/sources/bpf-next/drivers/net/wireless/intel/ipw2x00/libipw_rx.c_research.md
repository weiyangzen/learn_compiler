# Research: sources/bpf-next/drivers/net/wireless/intel/ipw2x00/libipw_rx.c

Source group: `group-002795-8400d14b2088`
Grouped report: `Docs/researches/groups/group-002795-8400d14b2088_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/ipw2x00/libipw_rx.c`
Purpose: main receive path for 802.11 data/management frames, including monitor delivery, decryption, fragment reassembly, 802.11-to-Ethernet conversion, scan/management IE parsing, and network cache maintenance.
Important symbols/configuration: `libipw_rx`, `libipw_rx_mgt`, fragment cache helpers, `libipw_rx_frame_decrypt[_msdu]`, `libipw_parse_info_param`, QoS IE parsing helpers, `libipw_process_probe_response`, duplicate suppression via `prev_seq_ctl`.
Dependencies: `libipw.h`, crypto plugin callbacks, Wireless Extensions spy update, skb linear access, 802.11 IE constants, kernel RX delivery APIs.
Integration role: central bridge between raw hardware-delivered 802.11 frames and higher Linux networking layers; also populates `libipw_network` scan cache and invokes driver callbacks for auth/beacon/probe/action/assoc handling.
Risks/study notes: assumes tasklet/softirq context and performs lots of in-place skb surgery; duplicate suppression is simplistic (`prev_seq_ctl`) and not per-peer/TID; IE parsing is tolerant of malformed elements and may partially populate networks; encryption policy is split across protected-bit checks, `open_wep`, EAPOL exceptions, and optional hardware-IV stripping, so RX security behavior is subtle.
