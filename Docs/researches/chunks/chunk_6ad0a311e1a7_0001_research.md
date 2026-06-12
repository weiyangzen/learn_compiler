# Chunk Research: chunk_6ad0a311e1a7_0001

Source: `sources/linux/drivers/accel/habanalabs/gaudi/gaudi_security.c`, lines 1-5152.

## Scope Summary

This chunk begins the Gaudi security/protection-bit implementation. It contains:

- Static range-register address tables for LBW and HBW security range programming.
- The local helper `gaudi_pb_set_block()`.
- The complete `gaudi_init_mme_protection_bits()` function.
- The beginning and most of `gaudi_init_dma_protection_bits()`, ending mid-function while programming DMA7 core protection masks.

The code is low-level MMIO programming. It primarily computes protection-bit shadow register addresses from Gaudi MMIO register constants and writes masks with `WREG32()`.

## APIs and Entry Points

- `gaudi_pb_set_block(struct hl_device *hdev, u64 base)` is a private helper at lines 477-485. It computes `pb_addr = base - CFG_BASE + PROT_BITS_OFFS`, then writes zero to every 32-bit protection-bit word until the offset reaches the next 4 KB boundary. The comment says this marks a block as protected.
- `gaudi_init_mme_protection_bits(struct hl_device *hdev)` is a private initializer at lines 487-1469. It protects MME block regions and selectively programs protection-bit words for MME control/QM registers.
- `gaudi_init_dma_protection_bits(struct hl_device *hdev)` starts at line 1471 and continues beyond this chunk. Within lines 1471-5152 it protects DMA interface blocks conditionally and programs DMA0-DMA7 QM protection-bit masks plus DMA0-DMA7 core masks through the middle of DMA7 core programming.
- The top-level public APIs are not defined in this chunk, but visible later references show these private initializers are called by `gaudi_init_protection_bits()` and ultimately by `gaudi_init_security()` outside this line range.

## Static Register Tables

Lines 11-13 define table sizes:

- `GAUDI_NUMBER_OF_LBW_RR_REGS` = 28.
- `GAUDI_NUMBER_OF_HBW_RR_REGS` = 24.
- `GAUDI_NUMBER_OF_LBW_RANGES` = 10.

Lines 15-199 define LBW range-register arrays:

- `gaudi_rr_lbw_hit_aw_regs`
- `gaudi_rr_lbw_hit_ar_regs`
- `gaudi_rr_lbw_min_aw_regs`
- `gaudi_rr_lbw_max_aw_regs`
- `gaudi_rr_lbw_min_ar_regs`
- `gaudi_rr_lbw_max_ar_regs`

Each LBW table has 28 register addresses. The address order covers DMA interface LBW protection registers first, then SIF router registers 0-7, then NIF router registers 0-7. The arrays split write/read direction (`AW`/`AR`) and hit/min/max registers.

Lines 201-469 define HBW range-register arrays:

- `gaudi_rr_hbw_hit_aw_regs`
- `gaudi_rr_hbw_hit_ar_regs`
- `gaudi_rr_hbw_base_low_aw_regs`
- `gaudi_rr_hbw_base_high_aw_regs`
- `gaudi_rr_hbw_mask_low_aw_regs`
- `gaudi_rr_hbw_mask_high_aw_regs`
- `gaudi_rr_hbw_base_low_ar_regs`
- `gaudi_rr_hbw_base_high_ar_regs`
- `gaudi_rr_hbw_mask_low_ar_regs`
- `gaudi_rr_hbw_mask_high_ar_regs`

Each HBW table has 24 register addresses. The order covers DMA interface down-channel security ranges, then SIF router control registers 0-7, then NIF router control registers 0-7. These tables are data dependencies for later range-register initialization outside this chunk.

## Control Flow

`gaudi_pb_set_block()` has one simple loop:

1. Convert a block base address into its protection-bit MMIO address by subtracting `CFG_BASE` and adding `PROT_BITS_OFFS`.
2. While the computed address still has a nonzero 4 KB page offset, write zero to the current protection-bit word and advance by four bytes.

`gaudi_init_mme_protection_bits()` proceeds in a fixed sequence:

1. Protects MME accelerator, SBAB, and PRTN blocks for MME0-MME3 using `gaudi_pb_set_block()`.
2. Writes zero to the last protection-bit word (`+ 0x7C`) of MME0-MME3 CTRL blocks and MME0/MME2 QM blocks.
3. Programs selected MME0 CTRL and QM protection-bit words with inverted masks (`~mask`).
4. Programs selected MME1 CTRL protection-bit words, then comments that MME1 is a slave and its whole QM block is protected with range registers.
5. Programs selected MME2 CTRL and QM protection-bit words with the same general shape as MME0.
6. Programs selected MME3 CTRL protection-bit words, then comments that MME3 is a slave and its whole QM block is protected with range registers.

The MME QM mask groups are organized by register page/word anchors, including global config/status, PQ, CQ, CP message bases, CP LDMA offsets, CP status/debug/user fields, arbiter credit/status fields, local range/rate-limit fields, APB gateway fields, and memory-init busy state. MME0 and MME2 receive the full QM treatment; MME1 and MME3 only get CTRL masks in this function.

`gaudi_init_dma_protection_bits()` begins with firmware-security-sensitive block protection:

1. If `!hdev->asic_prop.fw_security_enabled`, it protects selected DMA interface blocks for east-south, west-north, and east-north DMA interfaces, including down-channel blocks and `mmDMA_E_PLL_BASE`.
2. It always writes zero to the last protection-bit word (`+ 0x7C`) for DMA0-DMA7 QM blocks and DMA0-DMA7 core blocks.
3. It programs DMA0-DMA7 QM masks. Each DMA QM instance follows the same repeated register-family pattern: global config/status, PQ, CQ, CP message base, CP LDMA offset, CP status/current instruction/barrier/debug/user fields, arbiter config/credit/status fields, local range/rate-limit/APB gateway/error fields, and global memory-init busy.
4. It then programs DMA0-DMA6 core masks completely inside this chunk, and starts DMA7 core masks. The DMA core groups include CFG, PROT/security properties, read/write outstanding/cache/user/rate-limit/error fields, status fields, and read-debug/debug-counter fields.
5. The line range ends at line 5152 in the middle of the DMA7 core read/write/rate-limit/error mask group.

There are no dynamic loops in the MME or DMA initializer bodies. The code is a long, generated-style sequence of direct MMIO writes.

## State and Data Mutated

- Hardware protection-bit registers are mutated through `WREG32()`.
- `hdev` is passed through to `WREG32()` via macro expansion and is read directly for `hdev->asic_prop.fw_security_enabled`.
- Local state is limited to `u32 pb_addr`, `u32 mask`, and `u8 word_offset`.
- `pb_addr` is computed from a register address aligned to a 4 KB page plus `PROT_BITS_OFFS`.
- `word_offset` selects the relevant protection-bit word inside the protection-bit page using `((reg & PROT_BITS_OFFS) >> 7) << 2`.
- `mask` is built as a set of bits derived from register offsets: `1U << ((reg & 0x7F) >> 2)`.
- Most writes use `WREG32(pb_addr + word_offset, ~mask)`, so the listed registers in a group are treated differently from the rest of the word. Given the helper comment and surrounding sequence, this appears to protect whole blocks first and then selectively allow or configure access for specific registers.

## Dependencies

- Includes:
  - `gaudiP.h`
  - `../include/gaudi/asic_reg/gaudi_regs.h`
- Gaudi address constants come from generated/register headers, especially `mmMME*`, `mmDMA*`, `mmSIF*`, and `mmNIF*` symbols.
- `CFG_BASE` and `PROT_BITS_OFFS` are Gaudi constants from `include/gaudi/gaudi.h`.
- `WREG32` is a common HabanaLabs MMIO-write macro that dispatches through `hdev->asic_funcs->wreg`.
- `struct hl_device`, `hdev->asic_prop`, and `fw_security_enabled` are common driver data structures/fields from HabanaLabs common headers.
- Later code outside this chunk consumes the range-register arrays and calls the private initializer functions.

## Risks and Invariants

- The code relies on all grouped registers sharing the same protection-bit word derived from the chosen `pb_addr` and `word_offset` anchor. If a register constant moves to a different protection-bit word, the mask may silently program the wrong access bitmap.
- `mask` uses `1U << ((reg & 0x7F) >> 2)`. This assumes 32-bit register spacing and a maximum bit index of 31. Any malformed or unexpected register offset could make this invalid.
- `word_offset` is `u8`; current values appear small because `PROT_BITS_OFFS` is `0xF80`, but this is coupled to the hardware protection-bit layout.
- The repeated generated-style blocks make omissions and copy/paste mismatches hard to audit manually. Examples visible in this chunk include repeated MME0/MME2 and DMA0-DMA7 patterns where one missing register would not be structurally obvious.
- The chunk boundary cuts through `gaudi_init_dma_protection_bits()`, so the function cannot be understood as complete from this chunk alone.
- The condition around `fw_security_enabled` changes which DMA interface blocks are explicitly protected by this function. Correctness depends on firmware taking responsibility for those blocks when firmware security is enabled.

## Unresolved Cross-Chunk References

- `gaudi_init_dma_protection_bits()` continues past line 5152. The completion of DMA7 core mask programming, any remaining DMA blocks, and the function close are outside this chunk.
- The static range-register arrays are only defined here; their actual programming is performed later by `gaudi_init_range_registers_lbw()` and `gaudi_init_range_registers_hbw()` outside this chunk.
- `gaudi_init_mme_protection_bits()` and `gaudi_init_dma_protection_bits()` are private helpers; their call ordering relative to NIC, TPC, and range-register initialization is outside this chunk.
- `gaudi_init_security()` and `gaudi_ack_protection_bits_errors()` are declared in `gaudiP.h` but implemented outside this chunk.
- The meaning of zero versus one in protection-bit words is inferred from local naming and write patterns. The definitive semantic contract is in the hardware security model and common security helpers outside this chunk.
