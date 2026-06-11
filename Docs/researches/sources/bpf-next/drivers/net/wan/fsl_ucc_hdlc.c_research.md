# Research: sources/bpf-next/drivers/net/wan/fsl_ucc_hdlc.c

Source group: `group-002717-e87ea6daf982`
Grouped report: `Docs/researches/groups/group-002717-e87ea6daf982_research.md`

## `sources/bpf-next/drivers/net/wan/fsl_ucc_hdlc.c`
- Purpose: QUICC Engine UCC-based HDLC driver using QE UCC fast/TDM blocks, DMA buffer descriptors, and optional TDM/TSA routing.
- Important symbols/config: `utdm_primary_info`, `uhdlc_init()`, descriptor-ring setup in MURAM/coherent memory, TX/RX completion paths (`hdlc_tx_done()`, `hdlc_rx_done()`), NAPI poll/IRQ handlers, clock/loopback/HDLC-bus modes, PM suspend/resume state save/restore, and OF-based probe.
- Dependencies: QE/UCC/TDM subsystem APIs, MURAM allocators, coherent DMA, generic HDLC, platform/OF resource parsing, IRQs, NAPI, and private layout definitions from `fsl_ucc_hdlc.h`.
- Integration role: this is the hardware-facing engine for QE UCC HDLC ports. It configures UCC/TDM/QE registers, maintains BD rings in DMA memory, and presents a generic HDLC netdevice.
- Risks: visible remove path does not unregister the HDLC device or free the netdev allocated in probe, which looks like a real teardown leak/bug. `hdlc_map_iomem()` does global compatible-node lookups and raw `ioremap()`, so it is fragile in multi-instance systems and bypasses normal per-device resource management. The driver mixes old-style manual lifetime handling with many hardware-specific side effects, so unwind correctness matters.
- Study notes: `uhdlc_init()` is the key bring-up routine: UCC init -> optional TDM init -> PRAM/MURAM/BD allocation -> RX/TX buffer layout -> descriptor programming. TX copies skb payloads into a preallocated coherent TX area instead of mapping skb pages directly. RX path reconstructs packets from fixed-size ring buffers and strips HDLC framing/CRC depending on device type.
