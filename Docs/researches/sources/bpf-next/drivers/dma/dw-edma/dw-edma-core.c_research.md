# Research: sources/bpf-next/drivers/dma/dw-edma/dw-edma-core.c

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dw-edma/dw-edma-core.c`
- Central controller-independent eDMA layer built on `virt-dma`: manages descriptors/chunks/bursts, validates direction semantics, translates scatter-gather/cyclic/interleaved requests into chunked LL submissions, distributes IRQs, and bridges to hardware-specific `core_ops`.
- Important pieces are descriptor alloc/free (`dw_edma_alloc_desc/chunk/burst`), request state machine (`request`, `status`, `configured`, `non_ll`), transfer entrypoints (`dw_edma_device_prep_*`), completion/abort handlers, and interrupt-emulation support via an allocated virtual IRQ plus `ack_emulated_irq`.
- Dependencies: `dw-edma-core.h` contracts, `dw-edma-v0-core` / `dw-hdma-v0-core` registration, dmaengine/virt-dma, MSI data from the platform layer, and `chip->ops` callbacks for IRQ vector and PCI address translation.
- Integration role: this is the reusable engine backend that `dw-edma-pcie.c` instantiates; hardware-specific files only implement register-level operations and debugfs.
- Risks/study notes: list ownership is subtle because descriptors are progressively consumed chunk-by-chunk; pause/stop semantics are request-based rather than immediately hardware-synchronous, and non-LL HDMA mode changes chunking assumptions (`bursts_max = 1`), which is easy to miss when tracing behavior.
