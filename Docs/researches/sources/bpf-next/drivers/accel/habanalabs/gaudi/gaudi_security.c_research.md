# Research: sources/bpf-next/drivers/accel/habanalabs/gaudi/gaudi_security.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/accel/habanalabs/gaudi/gaudi_security.c`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/accel/habanalabs/gaudi/gaudi_security.c/chunk-e66e7cd71645-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/accel/habanalabs/gaudi/gaudi_security.c/chunk-e66e7cd71645-00002-of-00003_research.md` |
| 3 | 524288-679065 | `Docs/researches/chunks/sources/bpf-next/drivers/accel/habanalabs/gaudi/gaudi_security.c/chunk-e66e7cd71645-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-e66e7cd71645-00001-of-00003`

## `sources/bpf-next/drivers/accel/habanalabs/gaudi/gaudi_security.c` (chunk 1/3)

Purpose: this chunk is the hardware security-programming layer for the Gaudi accelerator. It defines MMIO register tables for range-restriction/protection state and begins the routines that program protection-bit maps for MME and DMA blocks during device init.

Important symbols/configuration:
- `GAUDI_NUMBER_OF_LBW_RR_REGS`, `GAUDI_NUMBER_OF_HBW_RR_REGS`, `GAUDI_NUMBER_OF_LBW_RANGES`: table sizes for low-bandwidth and high-bandwidth range-restriction register groups.
- `gaudi_rr_lbw_*` arrays: register-address tables for LBW read/write protection hits and min/max address ranges, split by AXI write (`AW`) and read (`AR`).
- `gaudi_rr_hbw_*` arrays: register-address tables for HBW security range hits plus base/mask low/high registers, again split by `AW` and `AR`.
- `gaudi_pb_set_block(struct hl_device *hdev, u64 base)`: clears protection-bit words for one block by writing `0` via `WREG32` from `base - CFG_BASE + PROT_BITS_OFFS` until the next 4 KB boundary.
- `gaudi_init_mme_protection_bits()`: explicitly programs protection masks for MME0-3 control/QM regions. It first clears whole protected blocks, then selectively writes `~mask` values so only chosen registers remain writable/readable.
- `gaudi_init_dma_protection_bits()`: similar setup for DMA IF/QM/core blocks. It conditionally clears some DMA interface blocks when `!hdev->asic_prop.fw_security_enabled`, then programs many QM/core protection-bit masks.

Dependencies:
- Includes `gaudiP.h` and generated register definitions from `../include/gaudi/asic_reg/gaudi_regs.h`.
- Relies on driver infrastructure/macros/types not shown here: `struct hl_device`, `WREG32`, `CFG_BASE`, `PROT_BITS_OFFS`, and the `mm...` register constants.
- Security behavior is partly gated by firmware policy via `hdev->asic_prop.fw_security_enabled`.

Integration role:
- This code is part of low-level ASIC bring-up/security hardening. It appears to translate Gaudi’s register map into protection-bit programming so higher-level driver code can operate while forbidden MMIO regions stay blocked.
- The large static register tables likely support later helper code that iterates over router/DMA/SIF/NIF range-restriction registers instead of hardcoding each access inline.

Risks:
- Extremely high duplication and hand-maintained register lists create a strong risk of missing, misordered, or wrong register constants.
- The masking scheme is easy to get wrong: `pb_addr`, `word_offset`, and bit selection derive from address bitfields, so a bad constant or copy/paste error can silently expose or lock out registers.
- Comments show asymmetric treatment of blocks, e.g. “MME 1 is slave, hence its whole QM block is protected”; such role assumptions are brittle if ASIC topology changes.
- The chunk is partial and truncates mid-function, so full coverage of DMA core setup and any validation/callers is not visible.

Study notes:
- Read this as a policy encoder for MMIO access control, not as algorithmic logic.
- The repeated pattern is: choose a protection-bits word page, compute bit positions from register offsets, OR them into `mask`, then write `~mask`.
- Distinguish two mechanisms visible here:
  - Range-restriction register tables (`gaudi_rr_*`) for router/DMA access windows.
  - Protection-bit programming (`gaudi_init_*_protection_bits`) for per-register access control inside blocks.
- The most valuable follow-up in later chunks is finding who calls these init routines and how the `gaudi_rr_*` tables are consumed.

### Chunk 2: `chunk-e66e7cd71645-00002-of-00003`

## `sources/bpf-next/drivers/accel/habanalabs/gaudi/gaudi_security.c`

Partial view of the Gaudi security/MMIO-hardening setup. This chunk is dominated by `gaudi_init_nic_protection_bits()` and the beginning of `gaudi_init_tpc_protection_bits()`, which program hardware “protection bits” for large register ranges across NIC queue managers and TPC blocks. The code computes a protection-bitmap word address from each register macro, accumulates bit positions for allowed/handled registers, then writes `~mask` via `WREG32(...)` into the protection-bit window.

Important visible symbols and configuration:
- `gaudi_init_nic_protection_bits(struct hl_device *hdev)`: enumerates NIC instances `NIC0` through at least `NIC4`, for both `QM0` and `QM1`, across global QM config, PQ/CQ state, CP message bases, LDMA offsets, arbitration, CGM, local range, and error/debug/status registers.
- `gaudi_init_tpc_protection_bits(struct hl_device *hdev)`: starts similar programming for TPC queue-manager and config spaces. It special-cases `!hdev->asic_prop.fw_security_enabled` by calling `gaudi_pb_set_block()` on `mmTPC[0-7]_E2E_CRED_BASE`, so firmware-security mode changes which TPC regions get blocked directly.
- Core helpers/patterns:
  - `WREG32(...)`: raw MMIO write primitive.
  - `PROT_BITS_OFFS`, `CFG_BASE`: used to translate normal register addresses into protection-bit MMIO space.
  - Addressing formula repeats everywhere:
    - `pb_addr = (reg & ~0xFFF) + PROT_BITS_OFFS`
    - `word_offset = ((reg & PROT_BITS_OFFS) >> 7) << 2`
    - `mask |= 1U << ((reg & 0x7F) >> 2)`
- Initial writes like `WREG32(mmNIC0_QM0_BASE - CFG_BASE + PROT_BITS_OFFS + 0x7C, 0);` appear to clear or seed the last bitmap word before per-word masks are written.

Dependencies and integration role:
- Depends on `struct hl_device`, especially `hdev->asic_prop.fw_security_enabled`.
- Depends heavily on ASIC-specific autogenerated register-offset macros such as `mmNIC0_QM0_GLBL_CFG0`, `mmTPC0_CFG_PROT`, etc.
- This is bring-up/security-initialization code for the Gaudi accelerator driver: it defines which MMIO registers remain accessible or protected for each engine block. The chunk also shows tail-end handling of DMA protection bits just before NIC setup, so the file likely centralizes protection-bit programming for multiple Gaudi subsystems.

Risks visible in this chunk:
- Extremely copy-paste-heavy. The same bitmask recipe is manually duplicated across many NIC/TPC instances and register groups, so omissions, wrong-instance macros, or stale register lists are easy to introduce.
- Hardware coupling is very tight. Any ASIC register-map change requires updating these hardcoded lists; missing one register can silently misconfigure security or break block initialization.
- Semantics are non-obvious. Because the code writes `~mask`, the exact allow/deny polarity is implicit in hardware behavior, not self-documenting here.
- No validation or abstraction is visible in this chunk: no table-driven generation, no sanity checks on overlapping words, and no visible tests.

Study notes:
- Read this as a whitelist/bitmap-construction routine rather than general device logic.
- The repeated grouping by `pb_addr` suggests each write programs one protection-bitmap word for a 4 KB register page subsection.
- The TPC section covers both QM registers and direct TPC config/debug/MBIST registers, so TPC protection is broader than queue-manager-only coverage.
- This chunk ends mid-`mmTPC1_CFG_TSB_CFG_MAX_SIZE` handling, so analysis should stop at the observed pattern and not assume how later TPC instances or other blocks are completed.

### Chunk 3: `chunk-e66e7cd71645-00003-of-00003`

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
