# Research: sources/bpf-next/drivers/net/ethernet/8390/apne.c

Source group: `group-002379-546e4faf0e47`
Grouped report: `Docs/researches/groups/group-002379-546e4faf0e47_research.md`

## `sources/bpf-next/drivers/net/ethernet/8390/apne.c`
Purpose: Amiga 1200 PCMCIA NE*000-compatible driver layered on the generic 8390 core.

Important symbols/configuration:
- Probe/init path: `apne_probe()`, `apne_probe1()`, `init_pcmcia()`.
- Board hooks: `apne_reset_8390`, `apne_get_8390_hdr`, `apne_block_input`, `apne_block_output`, `apne_interrupt`.
- Fixed I/O base `IOBASE 0x300`; optional manual config/mac defines are compile-time hacks for unsupported tuple handling.

Dependencies:
- Amiga PCMCIA/Gayle platform APIs, `8390.h`, generic `ei_netdev_ops`.
- Reads CIS tuples (`CISTPL_FUNCID`, `CISTPL_CFTABLE_ENTRY`, `CISTPL_CONFIG`) to configure the socket.

Integration role:
- Performs card/socket setup, detects NE1000/NE2000-style hardware from station PROM, installs board-specific DMA/interrupt callbacks, then delegates packet logic to `NS8390_init()` and exported `ei_*`.

Risks:
- Several comments note missing cleanup/re-enable paths around PCMCIA IRQ disable on probe failure.
- Manual config path is compile-time and brittle.
- Remote DMA helpers spin synchronously and rely on `ei_status.dmaing` for conflict detection only.
- Module-global `apne_owned` enforces singleton ownership.

Study notes:
- Good example of a classic 8390 “glue driver”: all interesting device logic is in I/O shims and socket setup, not packet scheduling.
