## Partial file: `sources/bpf-next/drivers/accel/habanalabs/gaudi/gaudi_security.c`

This chunk is the security-programming tail for Gaudi register access control. Most of it is a long, generated-looking sequence that clears protection-bit entries for TPC2-TPC7 register blocks, then it defines the top-level security initialization flow: low-bandwidth range registers, high-bandwidth range registers, and per-register protection bits.

**Purpose**
- Program hardware security policy into register-space metadata.
- Mark selected registers as secure-only by clearing their protection bits.
- Configure LBW/HBW range registers so bus transactions are filtered by address class.
- Apply a few errata/workaround writes during device security bring-up.

**Important symbols and configuration**
- `gaudi_init_protection_bits(struct hl_device *hdev)`
  - Central dispatcher for protection-bit setup.
  - If `!hdev->asic_prop.fw_security_enabled`, it opens selected PLL blocks with `gaudi_pb_set_block(...)`.
  - Then calls `gaudi_init_dma_protection_bits`, `gaudi_init_mme_protection_bits`, `gaudi_init_nic_protection_bits`, and `gaudi_init_tpc_protection_bits`.
- Large unnamed visible block before it
  - Tail of TPC protection-bit initialization, covering `mmTPC2_*` through `mmTPC7_*`.
  - Uses `pb_addr`, `word_offset`, and `mask` to map register addresses into protection-bit words.
  - Repeated `WREG32(pb_addr + word_offset, ~mask)` clears bits for listed registers, making them secure-only per the comment.
  - `WREG32(mmTPCx_QM_BASE - CFG_BASE + PROT_BITS_OFFS + 0x7C, 0)` and matching CFG write secure the PB control words themselves.
- `gaudi_init_range_registers_lbw(struct hl_device *hdev)`
  - Defines `lbw_rng_start[]`/`lbw_rng_end[]` for `GAUDI_NUMBER_OF_LBW_RANGES`.
  - Programs `gaudi_rr_lbw_hit_*`, `gaudi_rr_lbw_min_*`, `gaudi_rr_lbw_max_*` register arrays.
  - Encodes many hard-coded low-bandwidth address windows.
- `gaudi_init_range_registers_hbw(struct hl_device *hdev)`
  - Uses `DRAM_PHYS_BASE`, `SRAM_BASE_ADDR`, `PSOC_SCRATCHPAD_ADDR`, `PCIE_FW_SRAM_ADDR`, `SPI_FLASH_BASE_ADDR`.
  - Splits 64-bit addresses with `lower_32_bits`/`upper_32_bits`.
  - Programs HBW regions for DRAM, SRAM, scratchpad, PCIe FW SRAM, SPI flash, and optionally host.
  - Host protection is skipped when `gaudi->hw_cap_initialized & HW_CAP_MMU`.
- `gaudi_init_security(struct hl_device *hdev)`
  - Applies erratum `GAUDI0500` workaround when firmware security is disabled:
    - forces `mmMME[0-3]_{SBAB,ACC}_PROT = 0x2`
    - writes `0x1` to `0xC01B28` for RR/PB behavior on RAZWI
  - Then calls LBW/HBW range setup and protection-bit setup.
- `gaudi_ack_protection_bits_errors(struct hl_device *hdev)`
  - Empty stub in this chunk.

**Dependencies**
- Hardware MMIO macro `WREG32`.
- Device structures `struct hl_device` and `struct gaudi_device`.
- Many register-offset macros: `mmTPCx_*`, `mmMME*_*`, `gaudi_rr_*`.
- Capability/security flags: `fw_security_enabled`, `HW_CAP_MMU`.
- Address/layout constants: `PROT_BITS_OFFS`, `CFG_BASE`, `GAUDI_NUMBER_OF_*`.

**Integration role**
- This is bring-up code for Gaudi’s hardware security model.
- It sits below higher-level driver init and directly programs MMIO registers.
- The range-register routines and protection-bit routines complement each other:
  - range registers constrain addressable regions on buses,
  - protection bits constrain access to specific registers inside blocks.

**Risks**
- The TPC protection code is highly repetitive and hand-maintenance-hostile; a missed register or wrong macro silently weakens or breaks security policy.
- Security meaning is inverted: writing `~mask` clears protected bits while leaving others open. That is easy to misunderstand in refactors.
- Heavy use of hard-coded address windows and masks ties behavior tightly to this ASIC revision.
- Conditional behavior when firmware security is disabled changes access policy materially; callers must know which boot mode they are in.
- `gaudi_ack_protection_bits_errors` is empty here, so error latching/clearing is either unimplemented or elsewhere.

**Study notes**
- The block comment above `gaudi_init_protection_bits` is the key mental model: each 4KB register block reserves the last 128 bytes as a 1024-bit protection bitmap, indexed by register word offset and bit position.
- Read the TPC sequences as data tables expressed imperatively: each cluster computes one PB word and clears bits for a listed set of registers.
- `lbw_rng_start = base - 1` and `lbw_rng_end = end + 1` suggest boundary encoding with exclusive comparisons; verify against RR hardware docs before changing.
- The HBW setup distinguishes AW vs AR permissions by programming different hit masks (`0x1F` vs `0x1D`), which is likely a write/read policy distinction worth tracing in adjacent code.
