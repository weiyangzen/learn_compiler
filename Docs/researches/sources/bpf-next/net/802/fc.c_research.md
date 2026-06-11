# Research: sources/bpf-next/net/802/fc.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/802/fc.c`
- Purpose: helper routines to allocate and format Fibre Channel network devices.
- Important symbols: `fc_header()`, `fc_setup()`, exported `alloc_fcdev()`, `fc_header_ops`.
- Dependencies: FC device definitions (`<linux/fcdevice.h>`), netdevice API, SNAP/ARP constants.
- Integration role: supplies `hard_header` construction for FC netdevices, adding an LLC/SNAP header for IPv4/ARP traffic because those paths call `dev->hard_header` directly.
- Risks: only IPv4/ARP get SNAP encapsulation here; other protocols get bare FC header. Return of negative header length when destination is unresolved follows classic netdevice convention and callers must honor it.
- Study notes: `fc_setup()` sets device type `ARPHRD_IEEE802`, MTU `2024`, and broadcast address all-`0xFF`.
