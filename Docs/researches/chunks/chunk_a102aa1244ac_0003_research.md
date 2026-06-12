# Chunk Research: chunk_a102aa1244ac_0003

Source path: `sources/linux/drivers/accel/habanalabs/gaudi/gaudi_security.c`
Line range: 10059-13079

## Scope

This chunk starts in the middle of `gaudi_init_tpc_protection_bits()` and runs through the end of `gaudi_security.c`. It covers the tail of protection-bit programming for TPC1, full protection-bit programming for TPC2 through TPC7, the wrapper `gaudi_init_protection_bits()`, LBW and HBW range-register initialization, the public `gaudi_init_security()` entry point, and an empty `gaudi_ack_protection_bits_errors()` stub.

The protection-bit code is hand-expanded MMIO programming. It repeatedly computes a protection-bit register address and mask from Gaudi register macros, then writes `~mask` with `WREG32()` so selected register bits are cleared and therefore secure-only.

## APIs And Functions

- `gaudi_init_tpc_protection_bits(struct hl_device *hdev)` is already open before this chunk. The visible portion programs protected TPC queue-manager and TPC config registers for TPC2-TPC7 and the final TPC1 config/debug/MBIST group.
- `gaudi_init_protection_bits(struct hl_device *hdev)` initializes the whole register protection-bit model. It optionally secures PLL blocks when firmware security is disabled, then calls DMA, MME, NIC, and TPC protection initializers.
- `gaudi_init_range_registers_lbw(struct hl_device *hdev)` initializes low-bandwidth range registers for 10 address ranges across all LBW range-register instances.
- `gaudi_init_range_registers_hbw(struct hl_device *hdev)` initializes high-bandwidth range registers for DRAM, SRAM, PSOC scratchpad, PCIe firmware SRAM, SPI flash, and optionally host space.
- `gaudi_init_security(struct hl_device *hdev)` is the public security setup entry point. It applies a firmware-security-disabled MME erratum override, initializes LBW and HBW range registers, then initializes protection bits.
- `gaudi_ack_protection_bits_errors(struct hl_device *hdev)` is defined but empty.

## Control Flow

`gaudi_init_security()` is the top-level sequence visible in this chunk. If `hdev->asic_prop.fw_security_enabled` is false, it writes `0x2` to MME0-MME3 `SBAB_PROT` and `ACC_PROT` registers for erratum GAUDI0500 and enables a RAZWI return-value behavior via `WREG32(0xC01B28, 0x1)`. It then calls `gaudi_init_range_registers_lbw()`, `gaudi_init_range_registers_hbw()`, and `gaudi_init_protection_bits()` in that order.

`gaudi_init_protection_bits()` conditionally secures five PLL blocks through `gaudi_pb_set_block()` only when firmware security is disabled. It always invokes the DMA, MME, NIC, and TPC protection-bit initializers.

`gaudi_init_tpc_protection_bits()` has no loops in the visible range. The visible control flow is a long straight-line sequence of `pb_addr`, `word_offset`, and `mask` calculations followed by `WREG32(pb_addr + word_offset, ~mask)`. Each TPC instance repeats the same groups: QM global registers, producer queue registers, completion queue status/control registers, command-processor message/LDMA/current-instruction/barrier/debug/AXI-user registers, arbiter credit/status/rate-limit/local-range/indirect-gateway/error registers, and TPC CFG registers including protection, flags, base/subtract, stall, rate-limit, interrupt, ARUSER/AWUSER, opcode, debug memory, counters, and MBIST registers. For each TPC2-TPC7 block the code also writes the last protection-bit word for the TPC QM and CFG blocks to `0`, securing the protection bits themselves.

`gaudi_init_range_registers_lbw()` first fills two local arrays with 10 LBW start and end boundaries. It then loops over `GAUDI_NUMBER_OF_LBW_RR_REGS` and enables all 10 LBW ranges for both AW and AR hits by writing `(1 << GAUDI_NUMBER_OF_LBW_RANGES) - 1`. A nested loop writes per-range minimum and maximum values for AW and AR tables, using `(j << 2)` to address consecutive range slots.

`gaudi_init_range_registers_hbw()` loops over `GAUDI_NUMBER_OF_HBW_RR_REGS`. The first loop enables AW hit bits `0x1F` and AR hit bits `0x1D`, meaning the visible code enables five AW ranges but only DRAM, scratchpad, PCIe FW SRAM, and SPI flash on AR. The second loop writes low/high base and mask registers for each range. If `gaudi->hw_cap_initialized & HW_CAP_MMU` is set, the host-protection range at slot `+20` is skipped; otherwise slot `+20` is programmed with zero bases/masks and high mask `0xFFF80`.

## State And Data Effects

- All meaningful effects are MMIO writes via `WREG32()`. There are no returned status codes and no visible error handling.
- Protection-bit writes modify device access permissions. The comments in `gaudi_init_protection_bits()` state that cleared bits mean secure-only access, while set bits mean any entity can access the represented register.
- `pb_addr` and `word_offset` are transient locals used to locate the 32-bit word inside the protection-bit tail of a 4 KB register block. `mask` records the protected registers within that word.
- The TPC protection code writes inverted masks, so every bit not listed in `mask` becomes `1` for that protection-bit word. This preserves open access for non-listed registers in the same word while securing selected registers.
- LBW range-register state is initialized to block or classify accesses outside the 10 configured windows. The code uses start values one below the intended lower bound and end values one above the intended upper bound, matching the apparent exclusive-bound hardware convention.
- HBW range-register state protects DRAM first 512 MB, a write-only/read-restricted 128-byte SRAM area, PSOC scratchpad, PCIe firmware SRAM, SPI flash, and host space when the MMU is not initialized.
- `gaudi_ack_protection_bits_errors()` currently has no state effect despite its name.

## Dependencies

- The file-local range-register arrays and counts are defined before this chunk: `GAUDI_NUMBER_OF_LBW_RR_REGS` is 28, `GAUDI_NUMBER_OF_HBW_RR_REGS` is 24, `GAUDI_NUMBER_OF_LBW_RANGES` is 10, and arrays such as `gaudi_rr_lbw_hit_aw_regs[]`, `gaudi_rr_lbw_min_aw_regs[]`, `gaudi_rr_hbw_base_low_aw_regs[]`, and `gaudi_rr_hbw_mask_high_ar_regs[]` map logical range-register instances to MMIO addresses.
- Register-address and block-base macros such as `mmTPC2_QM_GLBL_CFG0`, `mmTPC7_CFG_FUNC_MBIST_MEM_9`, `mmMME0_SBAB_PROT`, and `mmTPC7_CFG_BASE` come from generated Gaudi ASIC register headers.
- Address constants are provided by Gaudi headers: `CFG_BASE`, `PROT_BITS_OFFS`, `DRAM_PHYS_BASE`, `SRAM_BASE_ADDR`, `PSOC_SCRATCHPAD_ADDR`, `PCIE_FW_SRAM_ADDR`, and `SPI_FLASH_BASE_ADDR`.
- `WREG32()`, `lower_32_bits()`, `upper_32_bits()`, `BIT()`, `struct hl_device`, `struct gaudi_device`, `hdev->asic_prop.fw_security_enabled`, and `hdev->asic_specific` are external driver/kernel dependencies.
- `HW_CAP_MMU` is defined in Gaudi private headers and controls whether the host HBW protection range is programmed.
- `gaudi_pb_set_block()`, `gaudi_init_dma_protection_bits()`, `gaudi_init_mme_protection_bits()`, and `gaudi_init_nic_protection_bits()` are defined before this chunk.

## Risks And Invariants

- The chunk starts mid-expression at line 10059. The first visible TPC1 block depends on `pb_addr = (mmTPC1_CFG_TSB_CFG_MAX_SIZE & ~0xFFF) + PROT_BITS_OFFS` from the previous line, so this range is not syntactically independent.
- The hand-expanded TPC2-TPC7 sequences must stay instance-aligned. A copied `mmTPCn_*` macro with the wrong TPC index would silently secure the wrong register bit or write the wrong protection-bit block.
- `word_offset` is `u8`; the formula intentionally maps bits 7-11 of the register address into byte offsets 0..124. This relies on `PROT_BITS_OFFS` being `0xF80` and on register addresses being word-aligned within a 4 KB block.
- The mask construction assumes all listed registers for one write share the same protection-bit word. If a future register macro moves across a 128-byte boundary, OR-ing it into the current mask would protect the wrong bit word.
- Several protection writes use `~mask` without explicit width masking. Because `WREG32()` writes 32 bits, the intent is clear, but changing `mask` type or write width would be risky.
- In multiple arbiter groups, `pb_addr` is based on `*_ARB_CFG_0` or `*_ARB_MST_CHOISE_PUSH_OFST_23`, while `mask` starts at a different register such as `*_ARB_CFG_1` or `*_ARB_SLV_CHOISE_WDT`. This may be correct if the registers share a protection word, but it is a fragile manual invariant.
- LBW and HBW range definitions are hard-coded constants. The comments describe sizes and regions, but there is no runtime validation that the masks still match header constants such as `PSOC_SCRATCHPAD_SIZE` or `PCIE_FW_SRAM_SIZE`.
- `gaudi_init_security()` has no failure path. Any MMIO write failure or hardware sequencing issue would need to be handled below `WREG32()` or elsewhere.
- The empty `gaudi_ack_protection_bits_errors()` may be intentional for Gaudi, but callers expecting it to clear protection-bit errors would get no action.

## Unresolved Cross-Chunk References

- The beginning of `gaudi_init_tpc_protection_bits()` is outside this chunk, including TPC0 and most TPC1 protection-bit programming plus the local declarations.
- The implementations of `gaudi_pb_set_block()`, DMA/MME/NIC protection initialization, and the file-local range-register address arrays are outside this chunk.
- The call sites for `gaudi_init_security()` and `gaudi_ack_protection_bits_errors()` are outside this file range, so initialization timing and expectations for the empty ack function are not visible here.
- The hardware semantics of the range-register hit/base/mask registers and the exact meaning of AW/AR hit masks are inferred from comments and register names; full definitions are in hardware documentation or generated headers outside this chunk.
- The generated register headers define all `mmTPC*`, `mmMME*`, and range-register addresses, but this chunk does not prove that grouped registers share the protection-bit words assumed by the manual masks.
