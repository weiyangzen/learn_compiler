# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_reg.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_reg.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_reg.h/chunk-4df28e02361b-00001-of-00002_research.md` |
| 2 | 262144-410612 | `Docs/researches/chunks/sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_reg.h/chunk-4df28e02361b-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-4df28e02361b-00001-of-00002`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_reg.h`

This chunk is the beginning of the `bnx2x` hardware register map header for the QLogic/Broadcom Everest network driver. It defines MMIO/GRC register offsets, bit masks, register sizes, access semantics, and a few memory/table sizes used by the driver to initialize, configure, monitor, and recover the device. The opening comment defines access annotations such as `R`, `RC`, `RW`, `ST`, `W`, `WB`, `WR`, which are important because many registers have side effects on read or write.

Important visible symbols are almost entirely `#define` constants grouped by hardware block prefix: `ATC_REG_*`, `BRB1_REG_*`, `CCM_REG_*`, `CDU_REG_*`, `CFC_REG_*`, `CSDM_REG_*`, `CSEM_REG_*`, `DMAE_REG_*`, `DORQ_REG_*`, `HC_REG_*`, `IGU_REG_*`, `MCP_REG_*`, `MISC_REG_*`, `NIG_REG_*`, `PBF_REG_*`, `PGLUE_B_REG_*`, `PRS_REG_*`, `PXP2_REG_*`, `PXP_REG_*`, `QM_REG_*`, `SRC_REG_*`, `TCM_REG_*`, and `TM_REG_*`. These correspond to core datapath, interrupt, DMA, queueing, parser, PCIe glue, management, and MAC/NIG blocks. The only non-macro declaration in this chunk is `extern const u32 dmae_reg_go_c[];`, which implies users need Linux integer types in scope before including or compiling this header.

The header’s integration role is ABI-like: C driver code writes and reads these numeric offsets through register access helpers elsewhere. It encodes hardware contracts for interrupts and parity handling (`*_INT_STS`, `*_INT_MASK`, `*_PRTY_STS`, `*_PRTY_MASK`, clear-on-read variants), flow control and buffering (`BRB1_*`, `PBF_*`, `NIG_*`), context and connection management (`CCM_*`, `TCM_*`, `CFC_*`, `CDU_*`), PCIe/DMA request plumbing (`PXP*`, `PGLUE_B_*`, `DMAE_*`), and queue scheduling (`QM_*`, ETS/WFQ registers). Several `_SIZE` macros define memory/table lengths, for example `CCM_REG_XX_DESCR_TABLE_SIZE`, `CFC_REG_INFO_RAM_SIZE`, `DMAE_REG_CMD_MEM_SIZE`, `IGU_REG_MAPPING_MEMORY_SIZE`, and `HC_REG_MAIN_MEMORY_SIZE`.

Dependencies are minimal at the C level: the include guard prevents multiple inclusion, and `u32` comes from kernel type definitions included by users of this header. At the hardware level, the constants depend on exact chip generation behavior. Many comments mention E1/E1H/E2/E3 B0 compatibility, multi-function/SR-IOV behavior, PF/VF indexing, and “removed” or “legacy” registers, so call sites must select registers by chip revision and mode.

Major risks are caused by side-effecting registers and strict sequencing. Examples visible here include clear-on-read status registers, write-one-to-clear/latch clear registers, initialization bits that must be set then reset, and a `BRB1_REG_FREE_LIST_PRS_CRDT` warning that invalid access order can hang the device. Some definitions are duplicated, such as `DORQ_REG_RSPB_CRD_CNT`, `MCP_REG_MCPR_CPU_PROGRAM_COUNTER`, and the `NIG_LLH0_BRB1_DRV_MASK_*` bit masks. There is also at least one suspicious-looking constant, `NIG_REG_P1_LLH_FUNC_MEM2_ENABLE 0x18460a`, whose address shape differs from surrounding aligned register offsets; treat such values as hardware-source data, but verify before editing.

Study notes: read this file as generated hardware documentation rather than ordinary logic. Prefixes identify hardware blocks; suffixes identify register purpose and often port/function instances. The comments are part of the contract: access width, clear behavior, initialization requirements, and PF/VF field layouts are as important as the numeric address. When tracing driver behavior, search call sites for these macros and pair them with register access helpers to understand ordering, masking, and chip revision checks.

### Chunk 2: `chunk-4df28e02361b-00002-of-00002`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_reg.h`

Partial view of a large BNX2X hardware register definition header. This chunk is almost entirely MMIO/register-map constants, bit masks, field shifts, block base addresses, and PHY/PCI/interrupt metadata for Broadcom BNX2X devices. It ends with the header guard close and includes one inline helper, `calc_crc8()`.

Important symbols/configuration:
- Storm/SEM/SDM/CM register blocks: `TSDM_REG_*`, `TSEM_REG_*`, `UCM_REG_*`, `USDM_REG_*`, `USEM_REG_*`, `XCM_REG_*`, `XSDM_REG_*`, `XSEM_REG_*`.
- MAC register definitions: `UMAC_*`, `XMAC_*`, `BIGMAC*`, `EMAC_*`.
- PCI/GRC/BAR layout: `GRCBASE_*`, `PCICFG_*`, `BAR_*`, `PCI_CONFIG_*`, `PXPCS_*`.
- PHY/MDIO definitions: large `MDIO_*` families covering CL73, PMA/PCS/XS/AN devices, Broadcom PHYs, Warpcore, GPHY, mailbox commands/status.
- Interrupt/attention plumbing: `AEU_INPUTS_ATTN_BITS_*`, reserved/general attention bits, `GENERAL_ATTEN_WORD()`, `GENERAL_ATTEN_OFFSET()`, IGU command/memory/config constants.
- Context validation helpers: `CDU_VALID_DATA()`, `CDU_CRC8()`, `CDU_RSRVD_VALUE_*()`, using `calc_crc8()`.
- Idle-check/debug register addresses near the end: `PXP_REG_*`, `PBF_REG_*`, `QM_REG_*`, `NIG_REG_*`.

Dependencies:
- Requires kernel-style integer typedefs `u8` and `u32`.
- `CDU_CRC8()` depends on the inline `calc_crc8()` defined later in the header.
- Several macros depend on constants not visible in this chunk, e.g. `MAX_SB_PER_PORT`, `NUM_OF_PORTS_PER_PATH`, `PXP_VF_ADRR_NUM_QUEUES`, `PXP_ADDR_QUEUE_SIZE`, and `PXP_ADDR_REG_SIZE`.
- The file is intended to be included by C code and possibly shared with generated/microcode-facing consumers, as visible comments mention chipsim, asm microcode, cpp microcode, and `Design.xml`.

Integration role:
- Acts as the canonical hardware ABI map between driver code and device registers.
- Driver code likely uses these constants with MMIO/indirect register access helpers to initialize blocks, configure MAC/PHY/link behavior, handle interrupts, manage SR-IOV/PF/VF mappings, inspect parity/error state, and run idle checks.
- The GRC base constants and block-local offsets are especially ABI-sensitive: changing numeric values would change physical hardware access behavior.

Risks:
- Register constants are high-risk to edit manually; wrong offsets or masks can cause device misconfiguration, link failure, interrupt loss, bad reset behavior, or unsafe NVRAM/PHY access.
- Duplicate-looking macro definitions appear intentionally or historically present, e.g. repeated `BAR_USTRORM_INTMEM`/related BAR constants and repeated `MDIO_TX0_TX_DRIVER_*` masks under TX1/TX2/TX3 sections. A cleanup could silently break users expecting existing names.
- The chunk begins mid-definition: `define TM_REG_LIN0_PHY_ADDR` is missing `#`, likely because the chunk starts after the first character, not necessarily because the source file is malformed.
- `CDU_RSRVD_VALUE_TYPE_B(_crc, _type)` references `_cid` and `_region` despite not accepting them as parameters in the visible macro body; this is suspicious in isolation, but should not be judged without seeing call sites or prior definitions.
- Bit shifts using `1L`/`1UL` encode width assumptions; care is needed across 32-bit/64-bit compilation contexts.

Study notes:
- Treat this header as hardware contract data, not ordinary application constants.
- Read symbols by subsystem prefix: `XCM/UCM`, `XSDM/USDM/TSDM`, `XSEM/USEM/TSEM`, `UMAC/XMAC/EMAC`, `MDIO`, `IGU`, `AEU`, `GRC`.
- Comments encode access semantics: `RW`, `R`, `W`, `RC`, `ST`, `WB`; `RC` means read-clear and is important for interrupt/parity handling.
- `calc_crc8()` implements a Verilog-derived CRC-8 over a 32-bit word plus seed CRC, used for CDU context reserved/validation values.
