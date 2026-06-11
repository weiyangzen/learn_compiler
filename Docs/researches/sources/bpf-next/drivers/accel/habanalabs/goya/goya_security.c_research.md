# Research: sources/bpf-next/drivers/accel/habanalabs/goya/goya_security.c

Source group: `group-000987-cba76c8b6af6`
Grouped report: `Docs/researches/groups/group-000987-cba76c8b6af6_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/goya/goya_security.c`
- Purpose: programs Goya’s register-access security model. It sets per-register protection bits and address-range filters for DMA/MME/TPC/PCIe/SRAM blocks, then exposes `goya_init_security()` as the top-level initializer.
- Important symbols: `goya_pb_set_block()` clears the protection-bit area for an entire 4 KB register block; `goya_init_mme_protection_bits()`, `goya_init_dma_protection_bits()`, and `goya_init_tpc_protection_bits()` selectively reprogram words so only specific registers remain protected; `goya_init_protection_bits()` handles common blocks and documents the protection-bit encoding; `goya_init_security()` also configures LBW/HBW range registers; `goya_ack_protection_bits_errors()` is currently empty.
- Dependencies: relies on `goyaP.h`, `goya_regs.h`, many `mm*` register-base/offset macros, `WREG32`, `lower_32_bits`, `upper_32_bits`, `DRAM_PHYS_BASE`, `DMA_MACRO_LBW_RANGE_BASE_R_MASK`, and `struct goya_device` via `hdev->asic_specific`.
- Integration role: this is hardware bring-up code. It bridges software policy to MMIO programming for register firewalls and host/DRAM access windows across DMA, MME, and TPC engines.
- Risks: the file is heavily hand-unrolled and repetitive, so a wrong register macro or copied mask can silently misprotect hardware; comments say protected bits are `0`, and most writes use `~mask`, but the `mmTPC_PLL_CLK_RLX_0` case writes `mask` after block-wide zeroing, so that special-case behavior must match hardware intent; the empty ack function suggests error handling for protection-bit faults is unfinished here.
- Study notes: the key model is in the comment above `goya_init_protection_bits()`:
  last 128 bytes of each 4 KB block hold 1024 protection bits, one per 32-bit register.
  `word_offset` comes from address bits 7..11 and the bit index from bits 2..6.
  `goya_init_security()` also duplicates LBW/HBW range programming across DMA macro, six MME routers, and eight TPC routers, with conditional HOST protection when `HW_CAP_MMU` is not initialized.
