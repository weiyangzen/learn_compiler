# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/core.c

Source group: `group-002784-69226edd91b6`
Grouped report: `Docs/researches/groups/group-002784-69226edd91b6_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/core.c`
- Purpose: central driver lifecycle and netdev glue: interface creation/removal, TX/RX paths, monitor/P2P netdev modes, bus bring-up/teardown, offload maintenance, debugfs hooks, and notifier handling.
- Important symbols: `brcmf_bus_started()` sequences attach of primary interface, preinit dcmds, feature detection, protocol init, cfg80211 attach, netdev registration, notifiers, and debugfs; `brcmf_add_if()/brcmf_remove_interface()` manage firmware-interface to netdev objects; `brcmf_netdev_start_xmit()` is the main Ethernet TX path.
- Dependencies: heavy coupling to cfg80211, proto, feature, firmware-event, P2P, bus, fwvid, fwil, and Linux netdevice/notifier APIs. Uses module settings from `common.h`.
- Integration role: this is the main orchestrator between transport-specific bus code and Linux networking/cfg80211 surfaces. It also mediates firmware crash/reset handling through scheduled bus reset work.
- Risks/study notes: several behaviors are intentionally defensive, such as filtering IAPP ADD frames to prevent firmware-induced disassociation, headroom expansion before TX, and timeout tracking for 802.1X frames. Error unwinding in `brcmf_bus_started()` is multi-stage and worth tracing carefully for ownership/lifetime assumptions.
