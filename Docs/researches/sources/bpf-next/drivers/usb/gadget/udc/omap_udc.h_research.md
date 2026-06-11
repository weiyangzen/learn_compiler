# Research: sources/bpf-next/drivers/usb/gadget/udc/omap_udc.h

Source group: `group-003427-6b501ffc61ee`
Grouped report: `Docs/researches/groups/group-003427-6b501ffc61ee_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/omap_udc.h`
- **Purpose:** Register map, bit definitions, and driver state structs for the OMAP UDC. It defines the MMIO ABI used by `omap_udc.c`.
- **Important symbols/config:** The `UDC_*` register and bit macros cover endpoint control, FIFO state, IRQs, DMA, and endpoint preconfiguration. `struct omap_req`, `struct omap_ep`, and `struct omap_udc` define runtime state, including DMA bookkeeping, EP0 flags, clocks, and OTG/transceiver hooks. `HMC_*` and `VBUS_*` macros describe SoC-specific mux/transceiver mode handling.
- **Dependencies:** Expects `UDC_BASE`, `omap_readw()/omap_writew()`, `omap_readl()/omap_writel()`, and CPU-family helpers from included OMAP SoC headers. Its register constants are tightly coupled to OMAP1 USB hardware semantics.
- **Integration role:** This header is the contract that lets `omap_udc.c` treat the hardware as a fixed register file while also modeling endpoints as gadget API objects. The split endpoint array convention is important: OUT endpoints are indexed directly, IN endpoints are stored at `ep[16 + num]`.
- **Risks:** Many bits have side effects and some registers are write-only, so read/modify/write patterns must be checked carefully. The implicit endpoint indexing scheme and the `ackwait`/`fnf`/`has_dma` flag mix make queue-state bugs easy to miss. HMC and VBUS behavior differ across OMAP15xx vs OMAP16xx/1710, so platform assumptions matter.
- **Study notes:** This file is best used as a decoding aid while reading `omap_udc.c`. Start with the endpoint/DMA register blocks, then the three structs, then the HMC/VBUS macros to understand probe-time platform branching.
