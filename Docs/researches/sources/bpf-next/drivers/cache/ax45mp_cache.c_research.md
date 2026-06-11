# Research: sources/bpf-next/drivers/cache/ax45mp_cache.c

Source group: `group-001080-7cb98b2a28fe`
Grouped report: `Docs/researches/groups/group-001080-7cb98b2a28fe_research.md`

## `sources/bpf-next/drivers/cache/ax45mp_cache.c`
Purpose: early-init RISC-V noncoherent DMA cache-maintenance support for Andes AX45MP L2 cache.

Important symbols/configuration: global `ax45mp_priv` stores L2 base and validated line size; cache ops are exposed through `ax45mp_cmo_ops`; hardware sequencing uses Andes CSRs `UCCTLBEGINADDR`/`UCCTLCOMMAND` for L1 and MMIO command/status registers for L2. DT compatible is `andestech,ax45mp-cache` and `cache-line-size` must equal `64`.

Dependencies: RISC-V nonstandard cache ops framework, DT resource lookup, `virt_to_phys()/phys_to_virt()`, and early init via `early_initcall()`.

Integration role: if no hardware CBOM interface exists (`riscv_cbom_block_size` nonzero case), the driver ioremaps the controller, validates the line size, and registers software cache ops for writeback/invalidate/writeback-invalidate used by noncoherent DMA paths.

Risks: global singleton design assumes one controller; maintenance converts physical DMA addresses back to kernel virtual addresses with `phys_to_virt()`, so it presumes direct mappings; L2 polling is busy-wait only; line size mismatch hard-fails setup. Returning success early when CBOM exists means the driver may map nothing and install no ops.

Study notes: `ax45mp_cpu_cache_operation()` is the real hardware algorithm. The DMA entry points only align ranges, disable local IRQs, and delegate to the per-line L1+L2 operation loop.
