# Research: sources/bpf-next/arch/xtensa/platforms/iss/network.c

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/platforms/iss/network.c`
- Purpose: simulator-backed Ethernet device support, currently via tuntap transport.
- Key symbols/config: `struct iss_net_private` stores transport state, netdev, timers, and stats; `tuntap_*` functions implement host TAP integration via `simc_open/ioctl/read/write/poll`. `iss_net_setup()` parses `ethX=...` early-boot arguments into a memblock-backed list, and `iss_net_init()` instantiates devices later.
- Dependencies/integration: Linux netdevice core, timers, platform devices, ISS simcalls, and host `/dev/net/tun`.
- Risks/study notes: RX is timer-polled, not interrupt-driven. Command-line parsing is permissive but fragile; invalid transport specs silently skip device setup after logging.
