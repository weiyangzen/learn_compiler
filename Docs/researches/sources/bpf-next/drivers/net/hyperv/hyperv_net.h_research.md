# Research: sources/bpf-next/drivers/net/hyperv/hyperv_net.h

Source group: `group-002681-e624b682b26f`
Grouped report: `Docs/researches/groups/group-002681-e624b682b26f_research.md`

## `sources/bpf-next/drivers/net/hyperv/hyperv_net.h`
- Purpose: central shared header for the Hyper-V network stack, defining the host/guest NVSP ABI, RNDIS message formats, device/channel state, feature constants, and helper interfaces.
- Important symbols: `struct netvsc_device_info`, `struct rndis_device`, `struct netvsc_channel`, `struct netvsc_device`, `struct net_device_context`, many packed NVSP/RNDIS/NDIS structs, and helper `netvsc_get_hash()`. Protocol version constants (`NVSP_PROTOCOL_VERSION_*`) and capability/offload structures are defined here.
- Dependencies/config: pulls in Hyper-V, RNDIS, jhash, and XDP headers. The many `__packed` wire structs and bitfield layouts are ABI-sensitive and are shared across `netvsc`, `rndis_filter`, and BPF support.
- Integration role: acts as the contract layer between driver source files and between guest driver code and Hyper-V host protocol. It also exposes public function prototypes used across the component objects named in the Makefile.
- Risks/study notes: this file mixes transport ABI, device-private runtime state, and feature flags, so changes here ripple widely. Packed bitfields, versioned offload structs, and message unions must remain layout-accurate. Constants like queue counts, buffer sizes, and hash table sizes directly bound memory use and datapath behavior. `netvsc_get_hash()` falls back to software hashing on addresses when configured L4 hashing is unavailable.
