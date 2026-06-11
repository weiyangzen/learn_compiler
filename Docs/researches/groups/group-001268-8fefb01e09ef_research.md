## `sources/bpf-next/drivers/dma/ppc4xx/adma.c`
- **Purpose:** DMAengine driver for AMCC PPC440SP(e) async DMA/XOR/RAID-6 hardware. It manages three engines (`DMA0`, `DMA1`, `XOR`) and exposes `memcpy`, `interrupt`, `xor`, `pq`, `pq_val`, and `xor_val` operations depending on engine capabilities.
- **Important symbols/configuration:** Global engine state is spread across `ppc440spe_adma_devices[]`, `ppc440spe_adma_chan_list`, `ppc440spe_rxor_state`, `chan_last_sub[]`, `chan_first_cdb[]`, `xor_last_linked`, `xor_last_submit`, and RAID-6 sysfs toggles (`driver_attr_devices`, `driver_attr_enable`, `driver_attr_poly`). Descriptor preparation is split across many helpers such as `ppc440spe_desc_init_*`, `ppc440spe_desc_set_*`, `ppc440spe_adma_prep_dma_*`, and `ppc440spe_chan_append()`.
- **Dependencies:** Heavy use of Linux `dmaengine`/`async_tx`, device tree (`of_*`), coherent DMA allocation, IRQ APIs, PowerPC DCR access, and register/descriptor layouts from local headers `adma.h`, `dma.h`, `xor.h`. The driver also depends on the generic DMAengine core via `../dmaengine.h`.
- **Integration role:** Probe configures per-engine MMIO/DCR state, allocates coherent descriptor pools, registers one `dma_device` per engine, and wires IRQ/tasklet cleanup. Runtime path is descriptor-centric: software slots are grouped, linked into per-channel queues, then pushed either into DMA FIFOs (`DMA0/1`) or XOR linked-command chains (`XOR`).
- **Notable behavior:** There are two different RAID-6 execution styles: WXOR on DMA0/1 and RXOR/Biskup-style chaining on DMA2/XOR. Channel selection is exported via `ppc440spe_async_tx_find_best_channel()`, which ranks channels by capability, idleness, and whether sources fit RXOR constraints.
- **Risks:** The file is highly stateful and relies on shared globals rather than per-device isolation; that makes concurrency, ordering, and multi-engine interactions fragile. Many invalid states end in `BUG()`/`BUG_ON()`, so malformed descriptor state or unexpected hardware behavior can panic the kernel. RXOR support is especially delicate because only one RXOR transaction is allowed globally and block size is programmed through shared MQ DCR state.
- **Study notes:** The core ideas to follow are: slot allocation/freeing, group transactions vs single-slot ops, DMA FIFO vs XOR linked-list submission, interrupt-driven cleanup in `__ppc440spe_adma_slot_cleanup()`, and the sysfs-controlled RAID-6 enable/test flow in `enable_store()` plus `ppc440spe_test_raid6()`.

## `sources/bpf-next/drivers/dma/ppc4xx/adma.h`
- **Purpose:** Private driver header defining PPC440SP(e) ADMA device/channel/software-descriptor structures and descriptor flag bits.
- **Important symbols/configuration:** Core casts are `to_ppc440spe_adma_chan()`, `to_ppc440spe_adma_device()`, and `tx_to_ppc440spe_adma_slot()`. Limits and IDs include `PPC440SPE_DMA0_ID`, `PPC440SPE_DMA1_ID`, `PPC440SPE_XOR_ID`, byte-count limits, `PPC440SPE_ADMA_THRESHOLD`, and `MQ0_CF2H_RXOR_BS_MASK`.
- **Dependencies:** Pulls in local hardware-layout headers `dma.h` and `xor.h`; structure fields are designed to mirror the DMAengine async_tx model and the engine-specific hardware descriptor formats.
- **Integration role:** `struct ppc440spe_adma_device` embeds `struct dma_device`; `struct ppc440spe_adma_chan` embeds `struct dma_chan`; `struct ppc440spe_adma_desc_slot` embeds `struct dma_async_tx_descriptor`. That layout is what lets the `.c` file bridge Linux DMAengine APIs to hardware descriptors.
- **Risks:** Descriptor flags are stored in a single `unsigned long` with many semantic overloads (`WXOR`, `RXOR`, `ZERO_P`, `ZERO_Q`, checks, interrupt, etc.), so correctness depends on consistent bit discipline. `reverse_flags[8]` and `rxor_cursor` imply nontrivial per-descriptor RXOR state that is easy to misuse.
- **Study notes:** The most important struct is `ppc440spe_adma_desc_slot`: it tracks physical/virtual descriptor storage, queue membership, group semantics, source/destination counts, RXOR bookkeeping, and completion-result storage.

## `sources/bpf-next/drivers/dma/ppc4xx/dma.h`
- **Purpose:** Register, bitfield, opcode, and descriptor definitions for the PPC440SPe DMA0/DMA1 engines and shared I2O block.
- **Important symbols/configuration:** FIFO sizing (`DMA0_FIFO_SIZE`, `DMA1_FIFO_SIZE`), config bits (`DMA_CFG_*`), descriptor opcodes (`DMA_CDB_OPC_*`), cued-XOR encoding (`DMA_CUED_*`), RXOR region encodings (`DMA_RXOR123`, `DMA_RXOR124`, `DMA_RXOR125`, `DMA_RXOR12`), and SG index constants.
- **Dependencies:** Consumed directly by `adma.c` for both descriptor construction and MMIO programming. `CONFIG_440SP` changes multiplier/region bit positions, so the ABI of encoded SG addresses is platform-dependent.
- **Integration role:** `struct dma_cdb`, `struct dma_regs`, and `struct i2o_regs` are the binary contract between the driver and hardware. `adma.c` writes these fields directly and assumes these layouts match the hardware manuals.
- **Risks:** Several control fields are encoded into upper address bits (`DMA_CUED_XOR_BASE`, multiplier offsets, region offsets), so address programming is not a simple physical-address write. The `CONFIG_440SP` conditional makes those encodings easy to get wrong when porting or auditing.
- **Study notes:** The key concept is that DMA CDB SG fields are overloaded: they may carry real addresses, XOR-path selectors, RXOR region selectors, and GF multipliers simultaneously.

## `sources/bpf-next/drivers/dma/ppc4xx/xor.h`
- **Purpose:** Register, bitfield, and descriptor definitions for the PPC440SPe XOR accelerator.
- **Important symbols/configuration:** `XOR_MAX_OPS` is 16 operands per command block. Control/status bits include `XOR_CBCR_*`, `XOR_SR_*`, `XOR_CRSR_*`, and `XOR_IE_*`. The core hardware formats are `struct xor_cb` and `struct xor_regs`.
- **Dependencies:** Used by `adma.c` to build XOR command blocks, detect completion/error states, link command chains, and program the XOR engine.
- **Integration role:** This header supplies the binary ABI for the XOR path, including operand arrays (`ops[16]`) and link/target fields used in software-built chains.
- **Risks:** `struct xor_cb` is packed and mixes link/control/operand state tightly; any field misuse directly corrupts hardware execution. The driver relies on `cbc` low bits as operand count and on high bits for control, so masking/order matters.
- **Study notes:** Compared with `dma.h`, this path is simpler structurally: one XOR CB can hold many operands, and linked-list execution is native, which explains why `adma.c` treats XOR submission very differently from DMA FIFO submission.

## `sources/bpf-next/drivers/dma/pxa_dma.c`
- **Purpose:** DMAengine driver for Marvell/PXA PDMA. It supports `memcpy`, slave SG, and cyclic transfers using the `virt-dma` framework plus per-channel hardware descriptor pools.
- **Important symbols/configuration:** Hardware register macros (`DCSR`, `DDADR`, `DCMD`, etc.), descriptor structs `pxad_desc_hw`/`pxad_desc_sw`, channel/physical-channel split (`pxad_chan`, `pxad_phy`), and alignment constants `PDMA_ALIGNMENT`, `PDMA_MAX_DESC_BYTES`. The “updater descriptor” created by `set_updater_desc()` is a notable completion-detection mechanism.
- **Dependencies:** Uses `virt-dma`, DMA pools, platform data / OF DMA translation, wait queues, and `linux/dma/pxa-dma.h`. Driver registration goes through `dmaenginem_async_device_register()`, not the plain async helper.
- **Integration role:** Virtual channels are mapped dynamically onto free physical channels by `lookup_phy()`, respecting priority. Descriptors are built in software, linked via `ddadr`, queued through `virt-dma`, then launched onto a physical channel with DRCMR mapping and DALGN alignment control.
- **Notable behavior:** The driver supports “hot chaining” (`pxad_try_hotchain()`), where new work is attached to an active hardware chain if alignment state permits. Misalignment is tracked both per-descriptor and per-channel because it changes the DALGN hardware bit and affects whether chaining is safe.
- **Risks:** Completion is inferred indirectly through the updater descriptor and address comparisons, so descriptor corruption or unexpected controller behavior could confuse residue/completion logic. Channel termination and physical-channel release are intertwined with DRCMR remapping, DALGN state, and `virt-dma` queues, making races possible if lock ordering changes.
- **Study notes:** The main execution model is: build N transfer descriptors plus 1 updater descriptor, optionally hot-chain onto a running channel, then let IRQs move completed `virt_dma_desc`s from `desc_issued` to completion. `pxad_residue()` is worth reading closely because it reconstructs in-flight progress from live hardware addresses.

## `sources/bpf-next/drivers/dma/qcom/Kconfig`
- **Purpose:** Build-time configuration entries for Qualcomm DMA drivers under `drivers/dma/qcom/`.
- **Important symbols/configuration:** Defines `QCOM_ADM`, `QCOM_BAM_DMA`, `QCOM_GPI_DMA`, `QCOM_HIDMA_MGMT`, and `QCOM_HIDMA`, with architecture/OF/IOMEM dependencies and `DMA_ENGINE` / `DMA_VIRTUAL_CHANNELS` selects where needed.
- **Dependencies:** `QCOM_BAM_DMA` explicitly requires `ARCH_QCOM` or `COMPILE_TEST && OF && ARM`; `QCOM_ADM` forbids `PHYS_ADDR_T_64BIT`; GPI is `ARCH_QCOM` only. BAM and GPI both select virtual channels.
- **Integration role:** This file controls which Qualcomm DMA backends are compiled and which DMAengine support layers get pulled in automatically.
- **Risks:** Kconfig constraints encode hardware assumptions; for example, `QCOM_ADM` excluding 64-bit `phys_addr_t` is a visible portability limit. GPI indentation uses spaces instead of the surrounding tab style, but functionally it still defines the symbol.
- **Study notes:** For the provided sources, `CONFIG_QCOM_BAM_DMA` is the relevant switch enabling `bam_dma.o`.

## `sources/bpf-next/drivers/dma/qcom/Makefile`
- **Purpose:** Object build map for Qualcomm DMA drivers.
- **Important symbols/configuration:** `obj-$(CONFIG_QCOM_BAM_DMA) += bam_dma.o` ties the BAM driver to its Kconfig symbol. HIDMA is split into multi-object aggregates (`hdma_mgmt-objs`, `hdma-objs`).
- **Dependencies:** Purely build integration with Kbuild; it assumes the object names match source file names and Kconfig symbols defined in `Kconfig`.
- **Integration role:** Selects which driver objects enter the kernel image/module build for Qualcomm DMA support.
- **Risks:** No logic risk in isolation; the main point is that BAM is a single-object driver while HIDMA is composite, which matters for source-to-binary mapping.
- **Study notes:** This file confirms that the visible BAM implementation is wholly in `bam_dma.c`.

## `sources/bpf-next/drivers/dma/qcom/bam_dma.c`
- **Purpose:** DMAengine slave-DMA driver for Qualcomm BAM (Bus Access Manager) blocks. It manages per-pipe descriptor FIFOs in external memory and supports device-to-memory and memory-to-device SG transfers.
- **Important symbols/configuration:** Main data structures are `bam_desc_hw`, `bam_async_desc`, `bam_chan`, and `bam_device`. Register layout is abstracted by `enum bam_reg`, `struct reg_offset_data`, and version-specific tables (`bam_v1_3_reg_info`, `bam_v1_4_reg_info`, `bam_v1_7_reg_info`). FIFO sizing is fixed by `BAM_DESC_FIFO_SIZE`, `BAM_FIFO_SIZE`, and `MAX_DESCRIPTORS`.
- **Dependencies:** Uses `virt-dma`, runtime PM, clocks, device tree DMA controller registration, coherent/write-combined DMA allocation, and per-version register maps from DT `compatible`. It also uses per-channel tasklets plus a device-level tasklet.
- **Integration role:** Probe reads DT execution-environment properties (`qcom,ee`, remote-control/power flags), enables the BAM clock, initializes register layout, creates virtual DMA channels, registers the DMAengine device, and registers an OF DMA controller. Runtime path writes hardware descriptors into a circular FIFO and advances hardware with `BAM_P_EVNT_REG`.
- **Notable behavior:** Descriptors are not submitted one-by-one to hardware; instead, `bam_start_dma()` packs as many as fit into the FIFO, tracks partial consumption with `curr_desc`, `num_desc`, and `xfer_len`, and uses `process_channel_irqs()` to retire or requeue partially consumed transactions. Channel configuration may be “remote controlled” or “powered remotely”, which changes whether the driver resets/programs the global BAM block locally.
- **Risks:** FIFO accounting (`head`/`tail`, wrap logic, `CIRC_SPACE`/`CIRC_CNT`) is central and easy to break. Partial-progress handling mutates `num_desc` and `curr_desc` in place, so bugs there would misreport residue or duplicate/skip segments. Termination resets hardware because queued descriptors may already be committed to the FIFO; that is safe only if the attached peripheral has already been quiesced.
- **Study notes:** The critical paths are `bam_chan_init_hw()`, `bam_prep_slave_sg()`, `bam_start_dma()`, `process_channel_irqs()`, and `bam_tx_status()`. Also note the distinction between BAM-global interrupts and per-pipe interrupts, and the runtime-PM pattern around most hardware touches.
