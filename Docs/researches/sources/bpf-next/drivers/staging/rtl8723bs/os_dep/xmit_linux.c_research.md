# Research: sources/bpf-next/drivers/staging/rtl8723bs/os_dep/xmit_linux.c

Source group: `group-003350-9a9c555e0cfb`
Grouped report: `Docs/researches/groups/group-003350-9a9c555e0cfb_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/os_dep/xmit_linux.c`
- Purpose: Linux transmit-path implementation for SKB-backed traffic, TX resource allocation, queue wake/stop policy, multicast-to-unicast conversion in AP mode, and packet-file reading helpers.
- Important symbols: `rtw_remainder_len()`, `_rtw_open_pktfile()`, `_rtw_pktfile_read()`, `rtw_endofpktfile()`, `rtw_os_xmit_resource_alloc/free()`, `rtw_os_pkt_complete()`, `rtw_os_xmit_complete()`, `rtw_os_xmit_schedule()`, `_rtw_xmit_entry()`, `rtw_xmit_entry()`.
- Dependencies/integration: implements declarations from `xmit_osdep.h`; used by `netdev_ops` in `os_intfs.c` and by monitor TX conversion code in `ioctl_cfg80211.c`.
- Risks: AP multicast-to-unicast replication copies and rewrites destination MACs in software; failure falls back to normal multicast TX. Queue-stop heuristics differ by `wifi_spec` and can affect throughput/latency. `pkt_file` logic depends on consistent SKB length progression.
- Study notes: `_rtw_xmit_entry()` is the best top-level read for outbound data behavior; it shows gating, flow control, AP special handling, and final dispatch to core TX.
