# Research: sources/bpf-next/drivers/char/xillybus/xillybus.h

Source group: `group-001090-a4c3646ec872`
Grouped report: `Docs/researches/groups/group-001090-a4c3646ec872_research.md`

## `sources/bpf-next/drivers/char/xillybus/xillybus.h`
- Purpose: shared structures and exported APIs for the PCIe/OF Xillybus implementation.
- Important symbols/config: `xilly_channel` and `xilly_endpoint` capture DMA ring/buffer state, open counts, wait queues, and endpoint registers; naming note explicitly says `wr_*`/`rd_*` are from the FPGA’s perspective.
- Dependencies/integration: consumed by `xillybus_core.c` and thin transport wrappers; exports `xillybus_isr()`, endpoint init/discovery/remove.
- Risks/study notes: the read/write naming inversion is easy to misuse when tracing data flow; channel state mixes DMA metadata, open semantics, and async signaling.
