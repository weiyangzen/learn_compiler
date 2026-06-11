# Research: sources/bpf-next/drivers/parport/daisy.c

Source group: `group-002943-7a6f813ed82c`
Grouped report: `Docs/researches/groups/group-002943-7a6f813ed82c_research.md`

## `sources/bpf-next/drivers/parport/daisy.c`
- Purpose: IEEE 1284.3 daisy-chain and multiplexor topology discovery and device opening logic.
- Important symbols/config:
  global `topology` list stores discovered `daisydev` records keyed by canonical device number.
  `parport_daisy_init()` discovers mux ports, clones `parport` instances for mux lanes, assigns daisy addresses, and probes device IDs.
  `clone_parport()` aliases a physical port for mux children.
  `cpp_daisy()` and `cpp_mux()` send command packets over the parallel port.
  `parport_open()` resolves a canonical device number into a registered `pardevice`.
- Dependencies:
  parport core APIs, IEEE 1284 device-id support, scheduler/signal helpers, spinlock protection for topology.
- Integration role: optional topology layer above the raw parport hardware, enabling multiple daisy-chained or multiplexed peripherals to be enumerated and addressed.
- Risks:
  global topology state spans all ports;
  repeated probe/reset flows depend on specific timing and status-line behavior;
  device-numbering gaps are acknowledged as poorly handled.
- Study notes:
  discovery is lazy per port and also registers a small `parport_driver` (`daisy_drv`) to stay integrated with port announcements;
  `assign_addrs()` both assigns daisy addresses and opportunistically fetches device IDs.
