# Research: sources/bpf-next/drivers/net/ethernet/xircom/xirc2ps_cs.c

Source group: `group-002676-93dd8e7e51fc`
Grouped report: `Docs/researches/groups/group-002676-93dd8e7e51fc_research.md`

## `sources/bpf-next/drivers/net/ethernet/xircom/xirc2ps_cs.c`
- Purpose/integration: legacy PCMCIA Ethernet driver for many Xircom/Accton/Compaq/Intel/Toshiba-branded 16-bit cards; handles CIS parsing, port/IRQ allocation, optional modem-function coexistence, direct register I/O, RX/TX, multicast filtering, manual MII bit-banging, suspend/resume, and ethtool/ioctl entry points.
- Important symbols/config: large register/page map (`XIRCREG*`), card taxonomy (`XIR_*`), module params (`if_port`, `full_duplex`, `do_sound`, `lockup_hack`), `struct local_info`, `xirc2ps_config()` resource choreography, `do_reset()`/`init_mii()` media setup, and PCMCIA ID table `xirc2ps_ids[]`.
- Dependencies/study notes: tightly coupled to the PCMCIA core and old-style port I/O (`inb/outb/insw/outsw`); receives frames entirely in interrupt context, uses a workqueue only for TX timeout recovery, and keeps a software multicast table limited to 9 exact addresses before falling back to broader filtering.
- Risks: global `maxrx_bytes` is shared across devices and adaptively mutated in IRQ context; card bring-up has many vendor/CIS heuristics and manual BAR/CCR programming paths, especially for modem combo cards; lack of NAPI and long IRQ loops make latency/backpressure behavior a likely maintenance hotspot.
