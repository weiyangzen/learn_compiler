# Research: sources/bpf-next/drivers/net/ethernet/sfc/io.h

Source group: `group-002641-bc146a1b4646`
Grouped report: `Docs/researches/groups/group-002641-bc146a1b4646_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/io.h`
MMIO abstraction layer for register access, including 32-bit and 128-bit CSR reads/writes, paged register addressing, and architecture-conditional fast paths (`EFX_USE_QWORD_IO`, `EFX_USE_PIO`). Core helpers are `efx_writeo`, `efx_writed`, `efx_reado`, `efx_readd`, `efx_paged_reg`, and the guarded page-register wrappers for RX/TX descriptor updates. It depends on `efx_nic` members such as `membase`, `reg_base`, `biu_lock`, and `vi_stride`, and it encodes hardware constraints in comments and `BUILD_BUG_ON_ZERO` guards. Risks are low-level and subtle: alignment/width assumptions, lock coverage only for certain CSR classes, and register whitelist macros that will intentionally reject unsupported call sites at compile time.
