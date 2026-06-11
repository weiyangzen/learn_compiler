# Research: sources/bpf-next/drivers/staging/media/ipu3/ipu3.c

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3.c`
- Purpose: PCI/core runtime for IPU3, including dummy-buffer management, CSS queue feeding, IRQ handling, streaming power-up/down, suspend/resume, and PCI probe/remove.
- Important symbols: queue/node mapping (`imgu_node_map`, `imgu_node_to_queue`, `imgu_map_node`), dummy buffer helpers, `imgu_queue_buffers()`, `imgu_s_stream()`, ISR pair `imgu_isr`/`imgu_isr_threaded`, `imgu_pci_probe()`.
- Dependencies: `ipu3.h`, CSS firmware/MMU/DMA mapping helpers (`ipu3-css-fw.h`, `ipu3-dmamap.h`, `ipu3-mmu.h`), PM runtime, PCI, IRQ APIs.
- Integration role: owns device lifetime and CSS interaction beneath the V4L2 layer; once V4L2 queues buffers, this file decides how they are turned into CSS queue submissions and completed back to userspace.
- Risks: queueing and completion are concurrency-heavy (`lock`, `streaming_lock`, `qbuf_barrier`, IRQ thread); dummy buffers hide missing optional buffers and can make debugging pipeline behavior harder; suspend waits up to 1s for CSS drain.
- Study notes: start with `imgu_queue_buffers()` and `imgu_s_stream()`; they explain the driver’s core contract better than probe/remove code.
