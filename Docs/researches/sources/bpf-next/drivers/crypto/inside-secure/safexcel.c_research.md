# Research: sources/bpf-next/drivers/crypto/inside-secure/safexcel.c

Source group: `group-001237-d7fd4e9b8c75`
Grouped report: `Docs/researches/groups/group-001237-d7fd4e9b8c75_research.md`

## `sources/bpf-next/drivers/crypto/inside-secure/safexcel.c`
Purpose: full SafeXcel EIP97/EIP197 driver, covering hardware probing, firmware loading, TRC cache setup, ring/IRQ/workqueue management, request dequeueing, result handling, and algorithm registration.  
Important symbols/configuration: `safexcel_probe_generic()`, `safexcel_hw_init()`, `eip197_trc_cache_*()` helpers, `eip197_load_firmwares()`, `safexcel_dequeue()`, `safexcel_handle_result_descriptor()`, and the large `safexcel_algs[]` registry spanning many algorithms and modes.  
Dependencies: PCI/platform infrastructure, firmware loader, DMA pools, per-ring threaded IRQs, workqueues, Linux crypto framework, and a large register/ABI surface from `safexcel.h`.  
Integration role: this is the higher-end sibling driver to EIP93; it discovers hardware capabilities, wires per-ring async execution, and exposes a much broader crypto feature set.  
Risks/study notes: global static algorithm templates are mutated with `priv`, so multi-device probing can overwrite shared state; PCI MSI vectors are allocated but no matching `pci_free_irq_vectors()` is visible; firmware fallback, cache probing, and ring batching make this file the main control-plane study target.
