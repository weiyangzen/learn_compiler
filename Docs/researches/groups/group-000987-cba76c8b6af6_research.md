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

## `sources/bpf-next/drivers/accel/habanalabs/include/common/qman_if.h`
- Purpose: defines the software-visible queue-manager descriptor ABI shared with hardware command queues.
- Important symbols: `struct hl_bd` is the primary-queue buffer descriptor with `ptr`, `len`, and `ctl`; `struct hl_cq_entry` is a completion-queue entry carrying one 32-bit `data` word; `HL_BD_SIZE` and `HL_CQ_ENTRY_SIZE` expose ABI sizes.
- Important bitfields: BD software control uses `BD_CTL_REPEAT_VALID_*` and `BD_CTL_SHADOW_INDEX_*`; BD hardware completion encoding uses `BD_CTL_COMP_OFFSET_*` and `BD_CTL_COMP_DATA_*`; CQ entry status uses `CQ_ENTRY_READY_*`, `CQ_ENTRY_SHADOW_INDEX_VALID_*`, and reuses the BD shadow-index field layout.
- Dependencies: only `linux/types.h`, but the little-endian field types (`__le64`, `__le32`) make this an endianness-sensitive hardware interface.
- Integration role: likely consumed by queue-manager, command-processor, and completion-handling code when allocating rings and encoding descriptors.
- Risks: this is a packed hardware ABI without explicit padding attributes, so any layout change is dangerous; software must respect little-endian encoding and the shared shadow-index convention between submission and completion paths.
- Study notes: the `ctl` field is split between software-authored submission metadata and hardware-authored completion metadata, so ownership/lifecycle of descriptor words matters when tracing queue behavior.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/cpu_if_regs.h`
- Purpose: auto-generated Gaudi CPU interface register offsets.
- Important symbols/configuration: address-override and AXI attribute registers (`mmCPU_IF_ARUSER_OVR`, `AWUSER_OVR`, `AXCACHE_OVR`, `PROT_OVR`, `MAX_OUTSTANDING`), queue setup registers (`PF_PQ_PI`, `PQ_BASE_ADDR_*`, `CQ_BASE_ADDR_*`, `EQ_BASE_ADDR_*`, `QUEUE_INIT`), and many interrupt triplets for TPC/DMA/SRAM/NIC/HBM plus SEI groups.
- Dependencies: intended to pair with MMIO access helpers elsewhere; this file provides offsets only, not field masks.
- Integration role: the register map enables CPU-side submission/completion setup and interrupt management for Gaudi blocks.
- Risks: because only raw offsets are provided, callers must know field encodings from separate mask/spec sources; as an auto-generated file it should be treated as hardware ABI, not manually edited logic.
- Study notes: the repeated `*_STS`, `*_CLR`, `*_MASK` pattern makes interrupt handling straightforward to scan; queue registers are grouped around `0x442200`, while fault/interrupt registers occupy the `0x442300` and `0x442400` ranges.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma0_core_masks.h`
- Purpose: auto-generated bit masks and shifts for the Gaudi `DMA0_CORE` block.
- Important symbols/configuration: engine enable/halt/flush (`DMA0_CORE_CFG_*`), source/destination base and tensor-size/stride fields, `DMA0_CORE_COMMIT_*` flags for transpose/dtype/lin/memset/compress/decompress/context ID, protection/security properties (`PROT`, `SECURE_PROPS`, `NON_SECURE_PROPS`), rate limiting, error configuration/cause, and debug/status fields.
- Dependencies: meant to be used with `dma0_core_regs.h` offsets; several fields split 64-bit addresses across LO/HI registers.
- Integration role: this is the encoding layer for building DMA transactions and interpreting core status/errors from MMIO reads/writes.
- Risks: some registers multiplex unrelated fields into the same word, notably `DMA0_CORE_DST_BASE_HI` carrying both upper address bits and `CTX_ID_HI`; callers must avoid clobbering unrelated bits. The many 32-bit “VAL” masks also mean width checking is entirely external.
- Study notes: `COMMIT` is the central control word for dispatch semantics; `ERR_CAUSE` distinguishes HBW/LBW and descriptor-overflow failures; `DBG_STS` exposes queue fullness/emptiness signals useful when diagnosing stalls.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma0_core_regs.h`
- Purpose: auto-generated MMIO offsets for the Gaudi `DMA0_CORE` block.
- Important symbols/configuration: offsets are grouped by engine control, source/destination tensor geometry, commit/completion programming, protection/security, AXI outstanding/rate-limit tuning, error reporting, and debug memory/status.
- Dependencies: pairs directly with `dma0_core_masks.h`; consumers need both offset and field definitions to program the block safely.
- Integration role: provides the fixed register-address ABI for DMA0 core setup, execution, status polling, and debug access.
- Risks: the file contains only addresses, so incorrect pairing with mask definitions or wrong 64-bit split ordering will produce silent MMIO bugs; because this is auto-generated, local edits would desynchronize software from hardware documentation.
- Study notes: the layout is compact and mostly contiguous from `0x500000`; the debug block starts around `0x500200`, which is useful when separating “run-time control” from “inspection” registers in traces.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma0_qm_masks.h`
- Purpose: auto-generated field definitions for Gaudi `DMA0_QM`, the queue-manager block serving primary queues, completion queues, command processor, arbiter, and clock-gating controls.
- Important symbols/configuration: `GLBL_CFG0/1` enable/stop/flush PQF/CQF/CP units; `GLBL_PROT` and `GLBL_ERR_CFG` control protection/error behavior; PQ and CQ families define base/size/PI/CI/credit/inflight fields; CP families define message bases, LDMA offsets, fence counters, current instruction, barrier config, and debug state; arbiter fields define crediting, master/slave routing, QoS, and error reporting.
- Dependencies: pairs with `dma0_qm_regs.h`; conceptually related to `qman_if.h` because both describe queue-manager-facing ABI pieces.
- Integration role: this is the low-level encoding needed to bring up queue rings, completion reporting, CP messaging, and arbitration for DMA0 submissions.
- Risks: the register families are highly indexed and not uniform: PQ has 4 instances, CQ/CP have 5, and some status/mask definitions have special `_4` variants. Off-by-one programming or using the wrong variant would be easy. Security-property registers also embed ASID/MMBP policy that higher layers must preserve.
- Study notes: fence overflow/underflow bits in global status expose CP synchronization failures; `CQ_CTL_*` packs repeat and control data together; the arbiter section is effectively a second subsystem inside the QM block, with 32 master-credit/status entries.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma0_qm_regs.h`
- Purpose: auto-generated MMIO offsets for the Gaudi `DMA0_QM` block.
- Important symbols/configuration: offsets cover global config/status, four PQ instances, five CQ instances, five CP message/LDMA/fence/status instances, a large arbitration sub-block, CGM/local-range controls, indirect APB gateway registers, and error-address/data capture.
- Dependencies: intended to be consumed with `dma0_qm_masks.h`; queue entry formats themselves come from `qman_if.h`.
- Integration role: establishes the hardware register layout used by queue-management and command-submission code for DMA0.
- Risks: the address space is large and indexed; software must keep queue-index assumptions synchronized with the hardware register families. The indirect gateway (`IND_GW_APB_*`) is especially sensitive because command/data/status sequencing is split across multiple registers.
- Study notes: naming makes the queue topology visible:
  `PQ_*_0..3` implies four submission queues.
  `CQ_*_0..4` and `CP_*_0..4` imply five completion/processor contexts.
  The arbitration block begins around `0x508A00`, clearly separated from the core queue state.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma1_core_regs.h`
- Purpose: auto-generated MMIO offsets for the Gaudi `DMA1_CORE` block.
- Important symbols/configuration: it mirrors `DMA0_CORE` register naming and layout almost exactly, but at base `0x520000` instead of `0x500000`.
- Dependencies: callers can usually reuse the same field masks as DMA0 core if the prototype is identical; this file only supplies offsets.
- Integration role: enables multi-engine code to target the second DMA core without changing programming model, only the register base.
- Risks: because the layout is near-identical to DMA0, copy/paste bugs can accidentally mix `DMA0_*` masks or base assumptions with `DMA1_*` offsets; any templated code should centralize the per-engine base selection.
- Study notes: this file is useful evidence that the DMA cores are replicated hardware instances with a shared programming interface, which often means driver code should prefer tables/macros over per-engine hand expansion.
