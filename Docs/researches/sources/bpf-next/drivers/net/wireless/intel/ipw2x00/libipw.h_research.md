# Research: sources/bpf-next/drivers/net/wireless/intel/ipw2x00/libipw.h

Source group: `group-002795-8400d14b2088`
Grouped report: `Docs/researches/groups/group-002795-8400d14b2088_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/ipw2x00/libipw.h`
Purpose: shared legacy 802.11 stack interface for Intel ipw drivers, covering frame/header structs, scan/network bookkeeping, QoS/security state, crypto plugin API, geo/channel metadata, RX stats, and driver callback hooks.
Important symbols/configuration: rate constants/masks; `struct libipw_device`, `libipw_network`, `libipw_security`, `libipw_crypto_ops`; inline helpers `libipw_get_hdrlen`, `libipw_get_payload`, `libipw_is_valid_mode`, rate classification helpers; exported APIs for RX/TX, geo, WEXT, and crypto registration.
Dependencies: kernel 802.11 headers, `cfg80211`, WEXT, `net_device`, skb, timers, list/spinlock infrastructure.
Integration role: this is the shared contract used by `libipw_*` implementation files and by hardware drivers such as `ipw2200`; it abstracts network discovery, encryption plumbing, and frame translation away from chipset-specific code.
Risks/study notes: the subsystem is legacy and bridges both cfg80211 and Wireless Extensions; `libipw_device` embeds many callback slots and mutable security state, so call sequencing matters; flexible-array and packed management-frame structs are part of on-air parsing ABI; inline header-length logic is central to both RX decryption and TX encapsulation.
