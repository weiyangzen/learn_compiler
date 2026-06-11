# Research: sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc.h

Source group: `group-003423-c0a6aeb18bf6`
Grouped report: `Docs/researches/groups/group-003423-c0a6aeb18bf6_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc.h`
- Purpose: central hardware/software contract for the BDC USB3 gadget driver: register map, bitfields, limits, state enums, core structs, and cross-file prototypes.
- Important symbols: controller constants like `BDC_CMD_TIMEOUT`, `NUM_SR_ENTRIES`, `NUM_BDS_PER_TABLE`; hardware structs `bdc_bd`, `bdc_sr`; software structs `bd_list`, `bd_transfer`, `bdc_req`, `bdc_ep`, `srr`, `bdc`; ep0/link enums `bdc_ep0_state`, `bdc_link_state`.
- Dependencies: gadget core, DMA APIs, debugfs types, endian helpers, unaligned accessors. Inline `bdc_readl/bdc_writel` centralize MMIO access.
- Integration role: every `.c` file depends on this header for shared layout and register semantics; the `bdc` object owns gadget state, PHYs, scratchpad, status ring, callback vectors, and delayed remote-wake work.
- Risks: register/bitfield density is high, endpoint numbering is hardware-specific (`1` is ep0, then `1out/1in/...`), and many behaviors depend on software-maintained flags (`BDC_EP_ENABLED`, `STALL`, `STOP`, `ignore_next_sr`).
- Study notes: learn the endpoint numbering and BD ring model first; most later logic is manipulating `bd_list` indices and decoding SR/XSF events against these structures.
