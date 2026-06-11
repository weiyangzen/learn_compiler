# Research: sources/bpf-next/drivers/crypto/caam/regs.h

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/caam/regs.h`
- Purpose: hardware-facing CAAM register/descriptor ABI header. It defines endian-aware MMIO helpers, DMA address conversion helpers, job-ring entry accessors, and the packed register maps for controller, job ring, assurance, queue interface, and DECO blocks.
- Important symbols/config: `caam_little_end`, `caam_imx`, `caam_ptr_sz` gate almost every accessor; `wr_reg32/64`, `rd_reg32/64`, `cpu_to_caam_dma*`, `jr_outentry_*`, `jr_inpentry_set` are the core software/hardware translation points. The many `struct` layouts and `#define` bitfields are ABI-sensitive and match specific CAAM eras/features.
- Dependencies/integration/risk: depends on Linux MMIO and endian helpers; downstream CAAM driver code must use these helpers rather than raw loads/stores or ring parsing breaks on LE/BE and 32/64-bit DMA variants. Main risk is silent corruption from wrong global mode setup or from treating these packed structures as portable C structs instead of exact wire/register layout.
