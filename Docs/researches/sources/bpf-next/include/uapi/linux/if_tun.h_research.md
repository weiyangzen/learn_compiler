# Research: sources/bpf-next/include/uapi/linux/if_tun.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/if_tun.h`
- Purpose: TUN/TAP character-device ioctl ABI and packet metadata/filter definitions.
- Important symbols: `TUNSET*`/`TUNGET*` ioctls; `IFF_*` flags for `TUNSETIFF`; offload bits `TUN_F_*`; `struct tun_pi`; `struct tun_filter`; `TUN_TX_TIMESTAMP`.
- Dependencies/integration: depends on `linux/if_ether.h` and `linux/filter.h`; used by userspace virtual network backends, hypervisors, VPNs, and test harnesses.
- Risks: flag space has historical quirks (`IFF_NO_PI` and `IFF_NOFILTER` both `0x1000` in different contexts); ioctl direction macros define strict ABI. Some ioctls are endian-support or eBPF-specific and may not be available on all kernels/configs.
- Study notes: separate device-creation/config (`TUNSETIFF`, ownership, persist, queues) from data-plane metadata (`tun_pi`, vnet hdr size, offload flags).
