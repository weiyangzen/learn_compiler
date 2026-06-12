# Chunk Research: chunk_047d726caf64_0001

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_blocks_linux_driver.h`
Line range: 1-4332

## Scope and Role

This chunk is the beginning of an auto-generated Gaudi2 Linux driver register block map. It contains the SPDX/copyright prologue, the include guard `GAUDI2_BLOCKS_LINUX_DRIVER_H_`, and preprocessor constants for Gaudi2 DCORE/TPC block base addresses, maximum offsets, and address-space section sizes.

The visible range is entirely declarative data. It defines no C functions, structs, enums, inline helpers, or runtime control flow. Its contract is a macro namespace consumed by Gaudi2 driver code to locate MMIO register blocks for Tensor Processor Core (TPC) engines and their embedded debug, configuration, queue-manager, and command-stream sub-blocks.

Within lines 1-4332 there are 1,439 `mm..._BASE` address macros, each normally paired with `<block>_MAX_OFFSET` and `<block>_SECTION` macros. The chunk covers complete block groups for `DCORE0_TPC0` through `DCORE0_TPC6`, `DCORE1_TPC0` through `DCORE1_TPC5`, and `DCORE2_TPC0` through `DCORE2_TPC4`. It then starts `DCORE2_TPC5` and stops after `DCORE2_TPC5_EML_TPC_CFG_KERNEL_TENSOR_2_SECTION`.

## Visible APIs and Data Contract

- Public macro API: every visible `mmDCORE..._BASE` macro expands to an unsigned 64-bit literal with `ull` suffix, for example `mmDCORE0_TPC0_ROM_TABLE_BASE 0x0ull` and `mmDCORE2_TPC5_EML_TPC_CFG_KERNEL_TENSOR_2_BASE 0x2A410A0ull`.
- Companion range metadata: non-`mm` macros with `_MAX_OFFSET` describe the maximum register offset expected inside a block, while `_SECTION` values describe the mapped/partitioned section span allocated for that block family.
- Naming hierarchy: macro names encode `DCORE<n>`, `TPC<n>`, and sub-block family. Visible sub-blocks include `ROM_TABLE`, `EML_SPMU`, `EML_ETF`, `EML_STM`, `EML_CTI`, `EML_FUNNEL`, `EML_BUSMON_0..3`, `QM_ARC_RTT`, `EML_CFG`, `EML_TPC_CFG`, `EML_QM_DCCM`, `EML_QM_ARCAUX`, `EML_TPC_QM`, and `EML_CS`.
- TPC configuration windows include repeated tensor and sync-object regions: `EML_TPC_CFG_KERNEL_TENSOR_0..15`, `EML_TPC_CFG_KERNEL_SYNC_OBJECT`, `EML_TPC_CFG_KERNEL`, `EML_TPC_CFG_QM_TENSOR_0..15`, `EML_TPC_CFG_QM_SYNC_OBJECT`, `EML_TPC_CFG_QM`, `EML_TPC_CFG_AXUSER`, and `EML_TPC_CFG_SPECIAL`.
- TPC queue-manager windows include `QMAN_WR64_BASE_ADDR0..15`, secured/non-secured `AXUSER`, `DBG_HBW`, `DBG_LBW`, `CGM`, and `SPECIAL`.

## Control Flow

There is no executable control flow in this chunk. The effective flow is compile-time substitution: consumers include this header, select a macro by DCORE/TPC/sub-block identity, and use the literal address or range metadata in register access tables and MMIO calculations.

The data itself is highly regular. Each full TPC group starts with low debug/trace blocks, moves through configuration and queue-manager sub-windows, and ends with `EML_CS`. The base address stride between consecutive TPC groups is generally `0x200000`, and DCORE groupings advance at larger aligned boundaries. This regularity is implicit in the generated macro values rather than expressed as code.

## State

The persistent state represented here is the Gaudi2 hardware address map as seen by the Linux driver. Important visible state includes:

- `DCORE0_TPC0` begins at `0x0` and ends its visible group with `mmDCORE0_TPC0_EML_CS_BASE 0x1FF000ull`.
- Complete DCORE0 TPC groups progress through `DCORE0_TPC6`, whose `EML_CS` base is `0xDFF000ull`.
- Complete DCORE1 TPC groups cover `DCORE1_TPC0` through `DCORE1_TPC5`, from `0x1000000ull` through the `DCORE1_TPC5_EML_CS` base at `0x1BFF000ull`.
- Complete DCORE2 TPC groups cover `DCORE2_TPC0` through `DCORE2_TPC4`, from `0x2000000ull` through the `DCORE2_TPC4_EML_CS` base at `0x29FF000ull`.
- Partial `DCORE2_TPC5` state begins at line 4282 with `mmDCORE2_TPC5_ROM_TABLE_BASE 0x2A00000ull` and reaches TPC CFG kernel tensor 2 at lines 4330-4332.

Several section sizes are intentionally larger than their immediate max offsets because they reserve a broader window for a generated block family. Examples include `QM_ARC_RTT_SECTION 0x35000`, tensor sections of `0x5000`, sync-object sections of `0x8000`, queue-manager `SPECIAL_SECTION 0x1B2180`, and command-stream sections of `0x1000`.

## Dependencies

This header has no local includes in the visible range, but it depends on the generated Gaudi2 ASIC register naming scheme staying aligned with other generated headers under `include/gaudi2/asic_reg/`.

Visible local consumers include:

- `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2_coresight.c`, which maps coresight components such as STM, ETF, funnel, bus monitor, and SPMU IDs to these `mm..._BASE` macros.
- `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2.c`, which uses TPC configuration bases such as `mmDCORE0_TPC0_EML_CFG_BASE` in device initialization/control tables.
- `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2_coresight_regs.h`, which computes per-register offsets by subtracting these block bases from generated register-address macros.

The macros are therefore foundational constants for register access, debug routing, queue-manager setup, and offset calculations elsewhere in the driver.

## Risks and Invariants

- This file is marked auto-generated and "DO NOT EDIT"; manual changes risk desynchronizing the Linux driver from the hardware register database that produced the map.
- Address literals must remain 64-bit unsigned values. Truncating them to 32-bit types in consumers would become more dangerous in later chunks where higher addresses appear, and this chunk already establishes the `ull` convention.
- The `_BASE`, `_MAX_OFFSET`, and `_SECTION` triplets form an implicit schema. Consumers that assume every block is exactly `SECTION == MAX_OFFSET` would be wrong for many windows.
- The chunk contains repeated definitions of names such as `DCORE*_TPC*_EML_CFG_SPECIAL_SECTION` near TPC CFG tensor 0 entries. They currently repeat the same value, but duplicate macro definitions can produce warnings or hide generator mistakes if values ever diverge.
- The chunk boundary is not a semantic boundary. It cuts through `DCORE2_TPC5`, so any per-TPC completeness analysis must merge this with the next chunk before declaring `DCORE2_TPC5` complete.
- Offsets and sections are only bounds metadata; they do not validate whether an individual register access is legal, initialized, privileged, or safe for the current device state.

## Unresolved Cross-Chunk References

- `DCORE2_TPC5` continues after line 4332. The next chunk should contain `DCORE2_TPC5_EML_TPC_CFG_KERNEL_TENSOR_3` onward, the rest of its TPC CFG/QM windows, and its `EML_CS` terminator.
- Later chunks are needed to cover additional DCORE/TPC groups, non-TPC engines, NIC/debug blocks, and the final `#endif` for the header guard.
- Per-register definitions such as `*_CTRL_REG`, `*_DBG_CNT_*`, and detailed field masks are not in this chunk; they live in other generated Gaudi2 register headers.
- Runtime behavior for how these bases are selected, remapped, or accessed is outside this header and must be read in Gaudi2 driver implementation files such as `gaudi2.c` and `gaudi2_coresight.c`.
