# Research: sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_hipd.h

Source group: `group-003283-635b679413ef`
Grouped report: `Docs/researches/groups/group-003283-635b679413ef_research.md`

## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_hipd.h`
Purpose: central private header for the `sym53c8xx_2` SCSI HBA driver. It defines compile-time limits, MMIO access macros, SCSI/script-facing data structures, DMA/addressing helpers, allocator interfaces, and the exported internal driver API.

Important symbols/configuration:
- Debug and behavior knobs: `DEBUG_*`, `DEBUG_FLAGS`, `sym_verbose`, `SYM_OPT_HANDLE_DEVICE_QUEUEING`, `SYM_OPT_LIMIT_COMMAND_REORDERING`.
- Hard limits derived from config macros: `SYM_CONF_MAX_TASK`, `SYM_CONF_MAX_TAG`, `SYM_CONF_MAX_QUEUE`, target/LUN caps, `NO_TAG`.
- Register access and ordering: `INB/OUTB/...`, `OUTL_DSP`, `OUTONB_STD`, `MEMORY_WRITE_BARRIER()`.
- Driver state enums/constants: `HS_*` CCB states, `SIR_*` software interrupt reasons, `XE_*` extended error bits, `NS_*` negotiation status.
- Core runtime structures: `sym_trans`, `sym_tcb[h]`, `sym_lcb[h]`, `sym_ccb[h]`, `sym_dsb`, `sym_hcb`.
- DMA-mode-dependent SG building: `sym_build_sge()` has distinct 32-bit, 40-bit, and segment-register-based 64-bit implementations.
- Memory-pool API and translation structures: `sym_m_pool`, `sym_m_vtob`, `__sym_calloc_dma`, `__vtobus`.

Dependencies:
- Linux MMIO/DMA APIs like `ioread*`, `iowrite*`, `dma_alloc_coherent`, `DMA_BIT_MASK`.
- Many opaque driver-local types/macros must come from other headers: `struct sym_reg`, `struct sym_tblmove`, firmware address structs, `MEMORY_WRITE_BARRIER`, `FE_LDSTR`, `cpu_to_scr/scr_to_cpu`, `SYM_HAVE_*`, `SYM_CONF_*`.

Integration role:
- Defines the ABI between C code and the controller’s SCRIPTS microcode. Many field offsets are explicitly constrained (`offset 0`, `< 256`, aligned bytes copied to scratch registers).
- Shapes controller lifetime: `sym_hcb` aggregates queues, firmware pointers, target tables, DMA state, and OS glue data.
- Exposes the internal function prototypes used by OS-specific glue and companion C files.

Risks:
- Very layout-sensitive: comments indicate offsets and alignment are semantically required by hardware/script code; any structure change can break runtime behavior.
- Heavy compile-time branching on `SYM_CONF_*`; configuration mismatches can silently alter queue sizes, DMA encoding, and script data-pointer semantics.
- `NO_TAG` is `256`, depending on `SYM_CONF_MAX_TAG_ORDER <= 8`; callers must not treat tag values as unrestricted bytes.
- Memory helpers assume cluster-sized allocations and a stable virtual-to-bus mapping model.

Study notes:
- Read this as the contract for the whole `sym53c8xx_2` driver.
- Trace `sym_ccb.phys` and `sym_hcb` first; they explain how command state is shared between host CPU and SCRIPTS engine.
- Pay attention to generic-vs-LOAD/STORE chips via `SYM_CONF_GENERIC_SUPPORT` and `FE_LDSTR`; that split affects data pointer handling.
