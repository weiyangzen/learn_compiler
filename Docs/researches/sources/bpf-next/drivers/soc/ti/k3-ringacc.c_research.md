# Research: sources/bpf-next/drivers/soc/ti/k3-ringacc.c

Source group: `group-003296-90ae51432727`
Grouped report: `Docs/researches/groups/group-003296-90ae51432727_research.md`

## `sources/bpf-next/drivers/soc/ti/k3-ringacc.c`
- Purpose: TI K3 Ring Accelerator driver exposing ring allocation, TI-SCI-backed ring configuration, DMA/message/proxy access paths, IRQ lookup, and DT/platform probe.
- Important symbols: `struct k3_ring`, `struct k3_ringacc`, `k3_ringacc_request_ring()`, `k3_ringacc_ring_cfg()`, `k3_ringacc_ring_push/pop()`, `k3_ringacc_dmarings_init()`, TI-SCI helpers `*_cfg_sci()`, reset helpers including DMA reset quirk handling.
- Dependencies/integration: depends on TI-SCI RM ring ops, TI-SCI INTA MSI allocation, coherent DMA memory, MMIO regions (`rt`, `fifos`, `proxy_*`), and DT properties such as `ti,num-rings`, `ti,sci`, `ti,sci-dev-id`, GP ring resource ranges.
- Risks: state is partly software-cached (`free`, `occ`, indices) and partly hardware-derived, so misuse/order bugs are easy; shared rings require a strict “first requester configures” contract; `k3_ringacc_ring_pop_tail_proxy()` and `k3_ringacc_ring_pop_tail_io()` both dispatch `POP_HEAD`, which looks like a real tail-pop bug.
- Study notes: the file has three data paths with different semantics: memory-backed ring mode, MMIO FIFO message mode, and proxy mode; DMA rings are special because forward/reverse halves share memory and only the forward half is configured through TI-SCI.
