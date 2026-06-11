# Research: sources/bpf-next/drivers/net/ethernet/natsemi/jazzsonic.c

Source group: `group-002600-cf3392c24524`
Grouped report: `Docs/researches/groups/group-002600-cf3392c24524_research.md`

## `sources/bpf-next/drivers/net/ethernet/natsemi/jazzsonic.c`
- Purpose: Platform driver glue for the SONIC Ethernet controller on MIPS Jazz systems, wrapping shared SONIC logic with Jazz-specific probing, MMIO register access, and resource management.
- Important symbols/configuration: `SONIC_READ/WRITE` macros use `dev->base_addr`; `known_revisions[]` checks silicon revision instead of MAC prefix; `sonic_probe1()` validates hardware, resets the controller, reads the MAC from CAP registers, sets `lp->dma_bitmode = SONIC_BITMODE32`, allocates descriptors, and installs `sonic_netdev_ops`; `jazz_sonic_probe()` allocates/registers the netdev and sets platform resources; shared implementation is pulled in by `#include "sonic.c"`.
- Dependencies: Platform device resources, DMA API, Jazz architecture headers, and the shared SONIC support from `sonic.h`/`sonic.c`.
- Integration role: Thin board/platform adaptation layer for the generic SONIC core.
- Risks: The `SONIC_READ/WRITE` macros cast `base_addr` directly to `volatile unsigned int *`, so this code assumes a very specific MMIO model. Inclusion of `sonic.c` means behavior is split between local glue and external shared code not shown here.
- Study notes: Distinguish what is local here from what comes from `sonic.c`: open/close wrappers, probe logic, and resource lifetime are local; packet handling and most controller behavior are inherited.
