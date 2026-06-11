## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/gaudi2_async_ids_map_extended.h`
- Purpose: auto-generated lookup table from fabric-controller event IDs (`fc_id`) to CPU-visible interrupt/message IDs plus handling policy.
- Important symbols: `enum event_reset_type` classifies fallout as `NONE`, `COMPUTE`, or `HARD`; `struct gaudi2_async_events_ids_map` carries `fc_id`, `cpu_id`, `valid`, `msg`, `reset`, and a 64-byte event name.
- Table shape: `gaudi2_irq_map_table[]` is a dense array indexed by `fc_id`; many early and trailing slots are placeholders with `valid = 0` and empty names, while valid entries cover PCIe, TPC/MME/EDMA/KDMA/PDMA ECC, HBM/HMMU/HIF/NIC/SM/XBAR faults, BMON/SPMU signals, VM alarms, queue-manager events, and firmware-originated messages.
- Integration role: consumers can classify events by severity and transport. `msg = 1` entries appear to represent firmware/queue-manager style notifications, while many hardware fault entries keep `msg = 0`.
- Dependencies: standalone except for normal C types; intended to be consumed by Gaudi2 interrupt/event handling code elsewhere.
- Risks: the table is `static` in a header, so every including translation unit gets its own full copy; many different `fc_id` values share the same `cpu_id`, so consumers must treat `cpu_id` as a multiplexed destination rather than a unique key; correctness depends entirely on generator output.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/gaudi2_coresight.h`
- Purpose: auto-generated enum indices for Gaudi2 debug/trace infrastructure, not MMIO addresses.
- Important symbols: five index spaces are defined: `gaudi2_debug_stm_regs_index`, `gaudi2_debug_etf_regs_index`, `gaudi2_debug_funnel_regs_index`, `gaudi2_debug_bmon_regs_index`, and `gaudi2_debug_spmu_regs_index`.
- Coverage: indices span TPC EML units, HMMUs, MME blocks, SMs, EDMAs, VDECs, PSOC/CPU/PMMU/ROT/KDMA, HBM memory controllers, and NIC debug blocks. `*_FIRST` and `*_LAST` delimit each domain for array sizing and iteration.
- Integration role: these enums are the contract for any array-of-registers or metadata tables used by coresight/debug code. They let code address “component N” symbolically without embedding raw integers.
- Dependencies: consumers need matching per-index tables elsewhere. This header alone does not define register addresses or layouts.
- Risks: ordering is the ABI here. Reordering or inserting values breaks any parallel array. Some families are intentionally asymmetric across domains, and `BMON` has non-monotonic suffix ordering in places (for example `_0, _1, _3, _2, _4`), so code must never infer structure from suffix names.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/gaudi2_fw_if.h`
- Purpose: shared firmware/driver interface constants for boot layout, mailbox layout, reset causes, and redundancy/binning state.
- Important symbols: `GAUDI2_EVENT_QUEUE_MSIX_IDX`, firmware offsets (`UBOOT_FW_OFFSET`, `LINUX_FW_OFFSET`), SRAM/mailbox base addresses, mailbox sizes/derived addresses, `GAUDI2_PLL_FREQ_LOW`, and `POWER_MODE_LEVELS`.
- Protocol enums: `enum gaudi2_fw_status` encodes staged bring-up (`PID`, `ARM`, `MGMT` up). `enum gaudi2_rst_src` is a bitmask-style reset-source set including cold/manual/PRSTN/soft/watchdog/FLR/ECC reset causes.
- Data structure: `struct gaudi2_redundancy_ctx` is `__packed` and endian-tagged (`__le32`, `__le64`), carrying redundancy counts and per-block masks for HBM, EDMA, TPC, VDEC, MME, NIC, RTR, HMMU/HIF, and XBAR isolation.
- Dependencies: this header assumes Linux endian/integer typedefs are already visible; it also depends on `GAUDI2_NUM_MME` for the `mme_pe_iso` array size.
- Risks/study notes: the interface is layout-sensitive because firmware and driver share it; the `LINUX_FW_OFFSET` comment says “8BM” but the value is `0x800000` (8 MiB); arithmetic-derived mailbox offsets should be treated as protocol ABI, not recomputed differently elsewhere.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/gaudi2_packets.h`
- Purpose: hardware packet format definitions for Gaudi2 command submission and packet validation.
- Important symbols: packet ID encoding lives in bits `[60:56]` via `PACKET_HEADER_PACKET_ID_SHIFT/MASK`; `enum packet_id` defines supported opcodes from `PACKET_WREG_32` through `PACKET_WREG_64_LONG`.
- Common control fields: `GAUDI2_PKT_CTL_*` macros define opcode and barrier bits (`EB`, `RB`, `MB`) in the 32-bit `ctl` word.
- Packet layouts: `struct gaudi2_packet` is a generic header plus flexible payload; typed packet structs cover NOP/STOP, register writes, long/short/protected messages, fence, linear DMA, repeat/wait/arb point, CB list, load-and-execute, and CP DMA.
- Specialized field macros: short message fields split SOB/monitor behavior; fence fields encode decrement/target/id; linear DMA fields expose write-completion, endianness, memset, and context ID bits.
- Dependencies/integration: uses `<linux/types.h>` and little-endian types. Higher-level queue or CS code can parse the header, validate `packet_id`, then cast `contents` to the matching packet struct.
- Risks: these structs are wire format, so padding/alignment/endian mistakes are fatal; flexible-array packets need caller-side length validation; `MAX_PACKET_ID` is derived from the bit-width, not the highest currently defined opcode.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/gaudi2_reg_map.h`
- Purpose: semantic aliases for PSOC scratchpad and related control/status registers used in the Gaudi2 driver/firmware handshake.
- Important symbols: aliases such as `mmPID_STATUS_REG`, `mmARM_STATUS_REG`, `mmCPU_RST_STATUS_TO_HOST`, `mmPID_CMD_REQ_REG`, `mmPID_CMD_RSP_REG`, watchdog GPIO registers, and boot-status/error scratchpads.
- Integration role: this header turns generic `mmPSOC_*` and `mmCPU_IF_*` register names into driver-meaningful names for boot flow, interrupt polling, update status, telemetry, and reset-source tracking.
- Dependencies: every alias expands to an MMIO macro defined in other generated register headers; this file is purely a naming layer.
- Notable behavior: the comment on `mmENGINE_ARC_IRQ_CTRL_POLL_REG` documents a lossy design where multiple ARC queue-full events can overwrite each other before firmware handles them.
- Risks/study notes: aliasing hides the physical register block, so debugging often requires resolving back to the underlying `mmPSOC_*` name; scratchpad semantics are protocol-dependent, not self-describing in hardware.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/gaudi2_special_blocks.h`
- Purpose: auto-generated inventory of “special blocks” for Gaudi2 as a macro-expanded initializer list.
- Important symbols: `GAUDI2_SPECIAL_BLOCKS` expands to many tuples keyed by `GAUDI2_BLOCK_TYPE_*` and base addresses. Visible block types include TPC, HMMU, MME, EU_BIST, SYNC_MNGR, HIF, RTR, SRAM, EDMA, DEC, PCIE, PSOC, PLL, PDMA, CPU, PMMU, XBAR, ROT, ARC_FARM, HBM, NIC, and XFT.
- Data pattern: each tuple contains a block type, a base MMIO address, and several numeric parameters that appear to encode replication count, sub-instance count, and stride/offset metadata.
- Integration role: consumers can build discovery tables for diagnostics, topology walking, or per-block register access without open-coding the hardware map.
- Dependencies: requires the block-type enum and the struct/tuple consumer definition from elsewhere; this file alone does not name the tuple fields.
- Risks: tuple semantics are opaque here, so misuse is easy without the companion struct definition; because this is a macro, errors surface only at the expansion site; generator accuracy is critical because the dataset spans large portions of the chip.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/cpu_ca53_cfg_masks.h`
- Purpose: auto-generated bitfield metadata for the Goya `CPU_CA53_CFG` register block.
- Important symbols: shift/mask pairs cover ARM execution mode/config (`AA64NAA32`, endianness, Thumb, VINITHI), reset vector low/high words, reset control, affinity, feature disable knobs, GIC peripheral base/IRQ config, power management, debug ROM base, debug mode enables, power/debug status, memory attributes, and PMU event inputs.
- Integration role: this is the companion to the `*_regs.h` address file; software writes/read-modify-writes raw MMIO registers using these masks instead of hard-coded literals.
- Dependencies: relies on matching `mmCPU_CA53_CFG_*` addresses from the register header.
- Risks: several fields are multi-bit per-core signals packed into a single register, so callers must apply shifts carefully; these macros are chip-generation-specific and should not be mixed with Gaudi/Gaudi2 definitions.
- Study notes: the block exposes full low-level CPU bring-up and debug control, so this header is relevant for boot, power-state inspection, and secure/debug gating analysis.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/cpu_ca53_cfg_regs.h`
- Purpose: auto-generated MMIO addresses for the Goya `CPU_CA53_CFG` block.
- Important symbols: addresses exist for core config, per-core reset vector LSB/MSB, reset control, affinity, disable/configuration registers, GIC configuration, power management, debug ROM/debug modes, power/debug status, memory attributes, and PMU registers.
- Integration role: provides the raw register offsets that pair with `cpu_ca53_cfg_masks.h` to form complete register programming definitions.
- Dependencies: intended to be used with the matching mask header; names mirror the mask groups one-for-one.
- Risks: address constants are bare and untyped, so all meaning comes from the paired mask file; incorrect pairing with another prototype’s masks would silently program the wrong fields.
- Study notes: duplicated `_0`/`_1` reset and PMU registers suggest per-core instances inside one CA53 cluster.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/cpu_if_regs.h`
- Purpose: auto-generated MMIO addresses for the Goya `CPU_IF` block.
- Important symbols: register names cover AXI `ARUSER/AWUSER` overrides and enable bits, cache/lock/protection override registers, max outstanding transactions, early BRESP, forced OK responses, CPU upper address bits, and AXI split interrupt state.
- Integration role: this block looks like the CPU-facing AXI bridge/interface configuration surface; low-level software can tune transaction attributes and observe interface faults.
- Dependencies: mask definitions are not shown in this prompt, so consumers likely pair these addresses with another generated mask header.
- Risks: override registers are easy to misuse because they can globally change transaction semantics; lack of local masks in this subset means readers need companion files before manipulating fields safely.
- Study notes: this header is small but important for tracing CPU-to-fabric behavior and workaround plumbing.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/cpu_pll_regs.h`
- Purpose: auto-generated MMIO address map for the Goya CPU PLL block.
- Important symbols: PLL numerator/feedback/divider registers (`NR`, `NF`, `OD`, `NB`), config/reset, lock and loss handling, divider factor/select/enable/busy sets, clock gating/relaxation, and frequency-calculation/reference-monitoring registers.
- Integration role: used by clock-management code to program CPU PLL frequency and validate lock/reference health.
- Dependencies: this file only supplies addresses; field masks are expected elsewhere.
- Risks: PLL programming is sequencing-sensitive, but this header captures none of that policy; writes to divider or reset registers without following hardware rules can destabilize clocks.
- Study notes: separate `DIV_FACTOR_*`, `DIV_SEL_*`, and `DIV_EN_*` banks imply multiple downstream clock outputs or domains hanging off the CPU PLL.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_ch_0_masks.h`
- Purpose: auto-generated bitfield metadata for Goya DMA channel 0 registers, spanning both linear DMA and tensor DMA modes.
- Important symbols: `DMA_CH_0_CFG0/1` expose outstanding-depth and read-buffer sizing; completion/error message registers are plain 32-bit halves; `DMA_CH_0_COMIT_TRANSFER` packs completion enables, no-snoop, source/destination increment disables, memset mode, tensor mode, and a high 16-bit control field.
- Status/rate limiting: `STS0-4` report busy state and context/transaction counts; read/write rate limiter enable/token/saturation/timeout fields exist for both directions.
- TDMA coverage: many per-dimension source/destination ROI, size, valid-elements, start-offset, and stride registers (`0..4`) define multidimensional transfers; `TDMA_CTL_DTYPE` selects data type.
- Integration role: pairs with the channel-0 address header to let the driver encode DMA descriptors or debug channel state.
- Risks: the API surface is large and split into low/high address halves, which invites truncation bugs; `COMIT_TRANSFER` is misspelled in the hardware interface and must be used verbatim; TDMA setup is dimension-heavy and easy to misprogram.
- Study notes: `MEM_INIT_BUSY` exposes SRAM/BIST-style status bits, showing the block has initialization state beyond normal transfer control.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_ch_0_regs.h`
- Purpose: auto-generated MMIO addresses for Goya DMA channel 0.
- Important symbols: address groups match the mask header exactly: config, error/completion mailboxes, LDMA src/dst/size, commit/status, rate limiting, TDMA control, five-dimensional src/dst ROI programming, and `MEM_INIT_BUSY`.
- Integration role: the raw-address half of the DMA channel 0 programming model; software combines these offsets with `dma_ch_0_masks.h`.
- Dependencies: tightly coupled to `dma_ch_0_masks.h`; names are intentionally parallel.
- Risks: because the register file is long and repetitive, off-by-one copy/paste bugs are a real maintenance hazard when mirrored into driver code or tests.
- Study notes: the base address is `0x401000`, and the TDMA region starts at `0x401100`, which is a useful split when skimming dumps.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_ch_1_regs.h`
- Purpose: auto-generated MMIO addresses for Goya DMA channel 1.
- Important symbols: the layout mirrors channel 0 almost exactly, from `CFG0` through `MEM_INIT_BUSY`, but at base `0x409000`.
- Integration role: provides the per-channel address bank for the second DMA engine instance; code can often reuse channel-0 masks/protocol with channel-specific addresses.
- Dependencies: no channel-1 mask header is shown here, so the visible subset suggests channel 0 masks may be reused because both blocks share the `DMA_CH` prototype.
- Risks: consumers must not assume the absence of a dedicated mask header means different semantics; the naming and layout strongly imply same-field encoding, but that contract comes from the shared prototype, not this file alone.
- Study notes: comparing this file with channel 0 is useful for deriving per-channel stride (`0x8000`) across DMA instances.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_ch_2_regs.h`
- Purpose: auto-generated MMIO addresses for Goya DMA channel 2.
- Important symbols: same register sequence as channels 0 and 1, rooted at base `0x411000`.
- Integration role: address bank for the third DMA channel instance; likely consumed by generic DMA code parameterized by channel base.
- Dependencies: like channel 1, this header needs either shared `DMA_CH` masks or a separate unseen mask file to become fully usable.
- Risks: repeated generated headers encourage generic code, but any code that hard-codes channel count or assumes contiguous bases should verify against the register map rather than only one file.
- Study notes: this file confirms at least three instances of the same DMA prototype in Goya and preserves the same TDMA/LDMA split as the earlier channels.
