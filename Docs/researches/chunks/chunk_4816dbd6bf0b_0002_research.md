# Chunk Research: chunk_4816dbd6bf0b_0002

Source path: `sources/linux/drivers/accel/habanalabs/gaudi/gaudi_security.c`  
Line range: 5153-10058

## Scope

This chunk covers the end of the DMA protection-bit initializer, all of
`gaudi_init_nic_protection_bits()`, and the beginning of
`gaudi_init_tpc_protection_bits()`. The code is almost entirely straight-line
MMIO programming that calculates protection-bit word addresses and writes
inverted bit masks with `WREG32()`.

## APIs and Entry Points

- Lines 5153-5184 are a continuation from the previous chunk inside
  `gaudi_init_dma_protection_bits()`. The visible tail protects DMA7 core
  status and debug-memory/debug-counter registers.
- `static void gaudi_init_nic_protection_bits(struct hl_device *hdev)` starts
  at line 5187 and completes at line 9155. It initializes protection bits for
  NIC0 through NIC4, queue managers QM0 and QM1 for each NIC.
- `static void gaudi_init_tpc_protection_bits(struct hl_device *hdev)` starts
  at line 9158 and continues beyond this chunk. Lines 9158-10058 cover the
  firmware-security gate, all TPC0 QM/CFG protection programming, all TPC1 QM
  programming, and the start of TPC1 CFG programming.

The functions are private helpers. The visible caller relationship is resolved
outside this chunk: `gaudi_init_protection_bits()` later calls
`gaudi_init_nic_protection_bits(hdev)` and
`gaudi_init_tpc_protection_bits(hdev)` after DMA and MME protection setup.

## Control Flow

- The DMA tail and the complete NIC initializer are straight-line register
  programming with no loops, returns, or error branches in this chunk.
- Each protection word follows the same pattern:
  - derive `pb_addr` from a representative register page using
    `(register & ~0xFFF) + PROT_BITS_OFFS`;
  - derive `word_offset` from bits 7-11 with
    `((register & PROT_BITS_OFFS) >> 7) << 2`;
  - build a `u32 mask` from one or more register offsets using
    `1U << ((register & 0x7F) >> 2)`;
  - write `~mask` to `pb_addr + word_offset`, clearing the selected protection
    bits and leaving unlisted bits set.
- `gaudi_init_nic_protection_bits()` begins each NIC instance by writing `0` to
  the final protection-bit word for both queue-manager blocks:
  `mmNICn_QM0_BASE - CFG_BASE + PROT_BITS_OFFS + 0x7C` and the matching QM1
  address. This secures the protection-bit registers themselves for that block.
- `gaudi_init_tpc_protection_bits()` has the only branch in the requested
  range. If `!hdev->asic_prop.fw_security_enabled`, it calls
  `gaudi_pb_set_block()` for `mmTPC0_E2E_CRED_BASE` through
  `mmTPC7_E2E_CRED_BASE`, securing full TPC E2E credential blocks before the
  per-register QM/CFG mask writes. It then proceeds unconditionally into TPC
  QM/CFG programming.

## State and Data Written

- The chunk mutates hardware protection-bit MMIO state only. It does not update
  software-owned persistent fields, allocate memory, return status, or acquire
  locks.
- Local state is limited to `u32 pb_addr`, `u32 mask`, and `u8 word_offset`.
  These locals are repeatedly overwritten for each protection-bit word.
- The meaning of the written value is inverted: a bit cleared in hardware means
  the represented register can only be accessed by a secured entity, while a bit
  left set permits non-secure access. The code therefore writes `~mask` after
  collecting the registers that should become protected.
- `gaudi_pb_set_block()` is used in the TPC branch to clear every protection-bit
  word in whole E2E credential register blocks. Its implementation is outside
  this chunk but visible earlier in the same source file.

## NIC Protection Coverage

`gaudi_init_nic_protection_bits()` programs ten queue-manager blocks:
`NIC0_QM0`, `NIC0_QM1`, `NIC1_QM0`, `NIC1_QM1`, `NIC2_QM0`, `NIC2_QM1`,
`NIC3_QM0`, `NIC3_QM1`, `NIC4_QM0`, and `NIC4_QM1`.

For each NIC/QM block, the same register families are protected:

- global configuration, global protection, secure/non-secure property, status,
  and message-enable registers;
- producer queue registers including base, size, PI/CI, config, ARUSER, and
  status fields;
- completion queue registers including status, pointers, sizes, controls, and
  FIFO counters;
- command processor message-base, LDMA offset, status/current-instruction,
  barrier, debug, ARUSER, and AWUSER registers;
- arbiter config, master-credit availability, choice/selection, inflight,
  message AXI user, state/status, error, credit-status, and CGM registers;
- local range, strict-priority/rate-limit/cache, indirect gateway, and global
  error address/data registers;
- `GLBL_MEM_INIT_BUSY` for the queue-manager block.

The implementation is manually unrolled rather than table-driven. The repeated
shape makes the intended coverage easy to compare across NIC instances, but any
register addition or typo must be replicated in every NIC/QM block by hand.

## TPC Protection Coverage in This Chunk

The TPC initializer begins by optionally protecting TPC0-TPC7 E2E credential
blocks when firmware security is disabled. It then writes the final protection
word for `TPC0_QM` and `TPC0_CFG`, programs TPC0 QM masks, and programs TPC0
CFG masks.

TPC0 QM coverage mirrors the NIC QM pattern: global config/properties/status,
PQ/CQ, CP message/LDMA/debug/user fields, arbiter credit and status groups,
local-range/rate-limit/cache/indirect-gateway fields, and
`GLBL_MEM_INIT_BUSY`.

TPC0 CFG coverage includes:

- `ROUND_CSR`;
- `PROT`, vector/scalar flags, config base/subtract, stall, icache base,
  read/write rate limits, MSS config, interrupt cause/mask, work-queue credits,
  ARUSER/AWUSER, and opcode execution;
- TSB max size, debug-memory access, TSB/WQ inflight counters, total counters,
  IRQ occupy counter, and functional MBIST control/pattern/memory registers.

After TPC0, the chunk writes the final protection word for `TPC1_QM` and
`TPC1_CFG`, completes TPC1 QM coverage with the same families as TPC0, and
starts TPC1 CFG coverage. The chunk ends after computing `word_offset` for
`mmTPC1_CFG_TSB_CFG_MAX_SIZE`; the mask construction and `WREG32()` for that
protection word continue in the next chunk.

## Dependencies

- `struct hl_device` and `hdev->asic_prop.fw_security_enabled` control whether
  TPC E2E credential blocks are protected wholesale.
- `WREG32()` is the MMIO write primitive used throughout the chunk.
- `gaudi_pb_set_block()` is called from the TPC branch and depends on `CFG_BASE`
  and `PROT_BITS_OFFS` to find a block's protection-bit range.
- Register-address macros such as `mmNIC0_QM0_GLBL_CFG0`,
  `mmNIC4_QM1_GLBL_MEM_INIT_BUSY`, `mmTPC0_QM_GLBL_CFG0`,
  and `mmTPC1_CFG_TSB_CFG_MAX_SIZE` come from Gaudi register definition headers.
- The address math relies on the Gaudi protection-bit layout documented later
  near `gaudi_init_protection_bits()`: the last 128 bytes of each 4 KiB register
  block contain one protection bit per register.

## Risks and Edge Cases

- There is no readback, timeout, or error handling for `WREG32()` writes. Any
  bus fault or register-map mismatch would not be detected locally.
- Manual unrolling creates high maintenance risk. NIC0-NIC4 and QM0/QM1 blocks
  must remain symmetric where hardware expects symmetry; a missed register in
  one block would silently leave that register accessible according to the
  default protection-bit state.
- The mask calculation assumes all registers grouped into one write share the
  same 4 KiB page and protection-bit word selected by the seed register. If a
  future register macro crosses a word boundary, its bit would be written to the
  wrong protection word.
- The code uses `~mask` with `mask` as `u32`, which is correct for `WREG32()` but
  relies on the write primitive treating the value as a 32-bit register value.
- `word_offset` is `u8`; the computed offsets are within the 128-byte
  protection-bit area, so this is expected, but the type would hide invalid
  larger offsets if the address math changed.
- The TPC E2E credential block behavior differs depending on firmware security.
  The reason those full blocks are only protected when firmware security is
  disabled is not explained in this chunk.

## Unresolved Cross-Chunk References

- The chunk begins inside `gaudi_init_dma_protection_bits()`. Earlier DMA7 setup,
  the start of the function, and DMA0-DMA6 coverage are in the previous chunk.
- `gaudi_pb_set_block()` is used here but defined earlier. Its behavior is
  summarized from the same source file, but the full helper body is outside the
  requested line range.
- `gaudi_init_tpc_protection_bits()` continues after line 10058. Remaining TPC1
  CFG mask writes and TPC2-TPC7 programming must be read in the next chunk.
- The top-level sequencing and comments that describe the protection-bit layout
  are later in `gaudi_init_protection_bits()`, outside this line range.
- Register macro definitions and `WREG32()` semantics are external to this file
  and must be resolved through the Habanalabs/Gaudi register and device headers.
