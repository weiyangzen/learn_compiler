# Research: sources/bpf-next/drivers/usb/host/ohci-mem.c

Source group: `group-003435-0f437c124afd`
Grouped report: `Docs/researches/groups/group-003435-0f437c124afd_research.md`

## `sources/bpf-next/drivers/usb/host/ohci-mem.c`
- Owns low-level OHCI memory lifecycle: controller-private init, DMA pool setup/teardown, and ED/TD allocation/free plus TD DMA reverse lookup.
- Important symbols/config: `ohci_hcd_init()`, `ohci_mem_init()`, `ohci_mem_cleanup()`, `dma_to_td()`, `td_alloc()/td_free()`, `ed_alloc()/ed_free()`; supports either `dma_pool_*` or `gen_pool_*` via `usb_hcd.localmem_pool`.
- Dependencies/integration: uses structures and hash layout from `ohci.h`; called from core init/stop and from queue code whenever URBs allocate TDs or endpoints allocate EDs. Risks/study notes: the TD hash must stay consistent with queue completion paths, and the local-memory-vs-DMA-pool split is ABI-relevant for platforms with bounce/local RAM constraints.
