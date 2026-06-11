## `sources/bpf-next/drivers/dma/bcm-sba-raid.c`
- Purpose: DMAengine wrapper for Broadcom SBA RAID offload accessed through a mailbox-backed ring manager; exposes one DMA channel with `DMA_INTERRUPT`, `DMA_MEMCPY`, `DMA_XOR`, and `DMA_PQ`.
- Key symbols/config: `struct sba_device` holds derived HW limits from DT-compatible version (`SBA_VER_1`/`_2`), preallocated coherent response/command pools, and request state lists; `struct sba_request` carries chained subrequests plus `brcm_message`/`dma_async_tx_descriptor`; command encoding is centralized in `sba_cmd_enc()` and the `sba_fillup_*_msg()` helpers.
- Dependencies/integration/risk: depends on the mailbox framework, Broadcom message ABI (`linux/mailbox/brcm-message.h`), RAID6 Galois tables, and core DMAengine cookie/callback helpers; large transfers are split into `hw_buf_size` chunks and chained so completion only fires when `next_pending_count` reaches zero; main study risks are fence/list-state interactions, mailbox backpressure (`sba_alloc_request()` only peeks and returns `NULL` on exhaustion), and the slow-path PQ generation for coefficients exceeding hardware limits.

## `sources/bpf-next/drivers/dma/bcm2835-dma.c`
- Purpose: BCM2835 DMA controller driver using the `virt-dma` framework for memcpy, slave SG, and cyclic audio-style transfers.
- Key symbols/config: `struct bcm2835_dmadev`, `bcm2835_chan`, and `bcm2835_desc` model a controller, one HW channel, and a control-block chain; `bcm2835_dma_create_cb_chain()` builds aligned DMA control blocks from a dma-pool, and `bcm2835_dma_create_cb_set_length()` handles lite-channel size caps and cyclic period boundaries.
- Dependencies/integration/risk: integrates with DT via `brcm,dma-channel-mask`, named IRQs or legacy IRQ layout, `of_dma_controller_register()`, and `virt-dma`; cyclic playback/record uses wrapped CB chains and special-case zero-page optimization for mem-to-dev silence; study the shared-IRQ interrupt filter, residue computation from live source/dest registers, and lite-vs-full channel constraints because those govern correctness under audio workloads.

## `sources/bpf-next/drivers/dma/bestcomm/Kconfig`
- Purpose: Kconfig surface for the MPC52xx BestComm subsystem and optional task families.
- Key symbols/config: `PPC_BESTCOMM` selects `PPC_LIB_RHEAP`; task modules `PPC_BESTCOMM_ATA`, `_FEC`, and `_GEN_BD` all depend on the core.
- Dependencies/integration/risk: tightly scoped to `PPC_MPC52xx`; the split shows the codebase is organized as a reusable engine plus protocol/peripheral-specific task microcode loaders; study note is that enabling peripheral users may require the matching task option, not just the core.

## `sources/bpf-next/drivers/dma/bestcomm/Makefile`
- Purpose: Build composition for BestComm core and task-specific objects.
- Key symbols/config: `bestcomm-core-objs := bestcomm.o sram.o`; task bundles pair C support code with embedded microcode arrays (`bcom_*_task.o`).
- Dependencies/integration/risk: object layout mirrors the Kconfig split and makes the microcode arrays first-class link inputs; useful when tracing symbol providers like `bcom_fec_rx_task[]` or `bcom_gen_bd_tx_task[]`.

## `sources/bpf-next/drivers/dma/bestcomm/ata.c`
- Purpose: Support library for the BestComm ATA task, handling task allocation, microcode loading, and RX/TX direction setup.
- Key symbols/config: `bcom_ata_init()` allocates a `bcom_task`, disables BestComm prefetch, loads `bcom_ata_task[]`, programs per-task vars/inc tables, and clears interrupts; `bcom_ata_rx_prepare()`/`_tx_prepare()` only rewrite increment fields and initiator selection.
- Dependencies/integration/risk: depends on the global BestComm engine (`bcom_eng`), SRAM-backed BD rings, and inline task register helpers from `bestcomm_priv.h`; risks are mostly ABI-coupling to the microcode variable layout and the unconditional prefetch disable because task correctness depends on that hardware quirk.

## `sources/bpf-next/drivers/dma/bestcomm/bcom_ata_task.c`
- Purpose: Encoded ATA BestComm microcode image shipped as a `u32` array.
- Key symbols/config: leading header packs magic/descriptor/var/inc sizes; remaining words are task descriptors followed by VAR and INC initial values.
- Dependencies/integration/risk: consumed by `bcom_load_image()` and interpreted according to the BestComm task ABI; the C file is effectively binary tooling data, so the main study task is matching comments and array layout with the variable structs in `ata.c`.

## `sources/bpf-next/drivers/dma/bestcomm/bcom_fec_rx_task.c`
- Purpose: Embedded BestComm microcode for FEC receive.
- Key symbols/config: same header-plus-descriptor format; comments annotate descriptor semantics and the trailing default VAR/INC slots.
- Dependencies/integration/risk: loaded by `bcom_fec_rx_reset()` which overwrites selected vars/inc fields before enabling the task; study note is that correctness depends on the struct field order in `fec.c` matching the microcode’s expected VAR indices.

## `sources/bpf-next/drivers/dma/bestcomm/bcom_fec_tx_task.c`
- Purpose: Embedded BestComm microcode for FEC transmit.
- Key symbols/config: larger descriptor image than RX, with trailing `VAR[13]-VAR[19]` and `INC[0]-INC[6]`; comments reveal self-modifying or EU-assisted behavior.
- Dependencies/integration/risk: paired with `self_modified_drd()` and `bcom_fec_tx_reset()` in `fec.c`; study the “2nd to last DRD” hack there, because TX setup depends on this binary layout not changing.

## `sources/bpf-next/drivers/dma/bestcomm/bcom_gen_bd_rx_task.c`
- Purpose: Embedded microcode for generic buffer-descriptor receive tasks.
- Key symbols/config: compact descriptor set with small VAR/INC footprint, reflecting a more generic FIFO-to-memory receive engine.
- Dependencies/integration/risk: loaded by `bcom_gen_bd_rx_reset()` and parameterized by caller-selected initiator/IPR; risk is the same ABI rigidity between array layout and the var/inc structs.

## `sources/bpf-next/drivers/dma/bestcomm/bcom_gen_bd_tx_task.c`
- Purpose: Embedded microcode for generic buffer-descriptor transmit tasks.
- Key symbols/config: descriptor array plus `VAR[9]-VAR[12]` and `INC[0]-INC[5]`; last descriptors are flagged/commented for terminal/interrupt behavior.
- Dependencies/integration/risk: driven by `bcom_gen_bd_tx_reset()` and PSC helper wrappers in `gen_bd.c`; useful study point is how TX and RX images differ in expected variable ordering and initiator usage.

## `sources/bpf-next/drivers/dma/bestcomm/bestcomm.c`
- Purpose: Core BestComm engine driver for MPC52xx: owns global engine state, task allocation, microcode loading, initiator patching, SRAM-backed descriptor tables, and OF probe/remove.
- Key symbols/config: `bcom_task_alloc()/free()` manage task numbers, IRQ mappings, BD SRAM, and private storage; `bcom_load_image()` validates `BCOM_TASK_MAGIC`, allocates descriptor SRAM on first load, and copies descriptor/VAR/INC blocks; `bcom_engine_init()` allocates TDT/context/VAR/FDT SRAM zones and programs hardware base registers.
- Dependencies/integration/risk: depends on the SRAM allocator, OF resources, `mpc52xx_sdma` register layout, and many inline BestComm helpers/macros; important integration role is exporting `bcom_eng` and generic task lifecycle APIs used by ATA/FEC/GenBD task drivers; risks are global singleton state, heavy reliance on microcode ABI, and direct register programming with minimal recovery if SRAM or OF setup is wrong.

## `sources/bpf-next/drivers/dma/bestcomm/fec.c`
- Purpose: BestComm helper layer for FEC RX/TX tasks.
- Key symbols/config: `bcom_fec_rx_init/reset()` and `bcom_fec_tx_init/reset()` allocate tasks, load the matching microcode array, fill task var/inc areas, reset BDs, and configure task pragmas/initiators; `self_modified_drd()` scans descriptors backwards to find a DRD location used by TX microcode.
- Dependencies/integration/risk: depends on the core engine APIs and global `bcom_eng`; RX and TX task layouts are distinct and TX explicitly depends on a stable microcode instruction ordering; the main risk is that the DRD self-modification hack is fragile and only documented by code comments.

## `sources/bpf-next/drivers/dma/bestcomm/gen_bd.c`
- Purpose: Generic BestComm FIFO/BD task support plus PSC-specific wrappers.
- Key symbols/config: `bcom_gen_bd_rx_init/reset()` and `_tx_init/reset()` parallel the FEC helpers but parameterize initiator/IPR/fifo; `bcom_psc_params[]` maps PSC indices to initiator/IPR constants; `bcom_psc_gen_bd_rx_init()` and `_tx_init()` are convenience frontends.
- Dependencies/integration/risk: integrates BestComm with PSC peripherals without embedding PSC logic into the core engine; study notes are the caller-provided initiator model and the PSC lookup table; visible risk is the stray `struct psc;` no-op inside `bcom_psc_gen_bd_tx_init()`, which looks harmless but suspicious.

## `sources/bpf-next/drivers/dma/bestcomm/sram.c`
- Purpose: Simple SRAM allocator used by BestComm for descriptors, task tables, contexts, and BD rings.
- Key symbols/config: singleton `struct bcom_sram *bcom_sram`; `bcom_sram_init()` maps the SRAM resource, creates an `rheap`, and currently attaches the whole zone; `bcom_sram_alloc()/free()` wrap `rh_alloc_align()`/`rh_free()` under a spinlock and return both virtual and physical addresses.
- Dependencies/integration/risk: depends on OF address translation, `request_mem_region()`, `ioremap()`, and `PPC_LIB_RHEAP`; integration role is foundational for every BestComm task and engine structure; notable study risk is that the code ignores any finer-grained region partitioning because `regaddr_p`/`psize` are hardwired to `NULL`/`0`, so all SRAM is treated as one allocator region.

## `sources/bpf-next/drivers/dma/cv1800b-dmamux.c`
- Purpose: DT DMA router for Sophgo CV1800/SG2000 DMAMUX, assigning peripheral request IDs and interrupt routing to physical DMA channels.
- Key symbols/config: `cv1800_dmamux_data` contains a `dma_router`, syscon `regmap`, lock, free/reserved lockless lists, and a bitmap of mapped peripherals; macros encode channel remap registers and per-CPU interrupt mux bits; `cv1800_dmamux_route_allocate()` validates `<devid, cpuid>`, grabs/records a channel, rewrites the client DMA spec to one cell, and programs syscon registers.
- Dependencies/integration/risk: integrates through `of_dma_router_register()` and a parent syscon regmap; the code is ABI-sensitive to register bit packing and DT `dma-masters`; the visible risk is lifecycle handling in `cv1800_dmamux_free()` because it clears hardware state but does not obviously clear `mapped_peripherals` or move the map back to `free_maps`, so channel reuse semantics deserve close scrutiny.

## `sources/bpf-next/drivers/dma/dma-axi-dmac.c`
- Purpose: DMAengine driver for Analog Devices AXI-DMAC soft IP, supporting uni-directional slave DMA, cyclic, interleaved, SG, and peripheral DMA vector transfers.
- Key symbols/config: `axi_dmac_chan` caches hardware capabilities and alignment rules; `axi_dmac_desc`/`axi_dmac_sg` manage coherent HW descriptor rings; `axi_dmac_detect_caps()` probes register behavior to discover SG, 2D, cyclic, partial-transfer, and address-width support; prep paths split buffers into aligned SGs and can build cyclic loops in software or hardware.
- Dependencies/integration/risk: depends on `virt-dma`, ADI version registers/macros, OF child-channel metadata for old cores, and coherent DMA descriptors; integration role is a feature-rich reference driver that bridges hardware queue semantics to DMAengine cookies/callbacks/residue; visible risks include complex cyclic-to-EOT transition logic, partial-transfer bookkeeping, and a suspicious `kfree(desc)` in `axi_dmac_prep_peripheral_dma_vec()` on validation failure that bypasses `axi_dmac_free_desc()` and would leak the coherent HW descriptor allocation.

## `sources/bpf-next/drivers/dma/dma-jz4780.c`
- Purpose: Ingenic JZ47xx/XBurst DMA controller driver implementing memcpy, slave SG, and cyclic transfers with descriptor blocks interpreted by hardware.
- Key symbols/config: `jz4780_dma_hwdesc` matches the HW ABI (`dcm/dsa/dta/dtc`); `jz4780_dma_desc` wraps a dma-pool block of descriptors; SoC behavior is parameterized by `jz4780_dma_soc_data` flags such as `PROGRAMMABLE_DMA`, `PER_CHAN_PM`, and `BREAK_LINKS`; `jz4780_dma_setup_hwdesc()` derives transfer width/burst encoding from addresses, lengths, and slave config.
- Dependencies/integration/risk: integrates with `virt-dma`, per-SoC DT matches, optional legacy DT control-register offset handling, and OF DMA xlate with transfer-type arguments; study the cyclic workaround where callback-enabled cyclic lists are deliberately unlinked and resubmitted one period at a time, plus the IRQ path’s handling of false positives, halt/address errors, and per-channel clock gating.

## `sources/bpf-next/drivers/dma/dmaengine.c`
- Purpose: Core DMAengine subsystem implementation: device/channel registration, sysfs/debugfs exposure, channel allocation APIs, dependency handling, managed helpers, and unmap metadata pools.
- Key symbols/config: global registries are `dma_device_list`, `dma_list_mutex`, and `dma_ida`; channel balancing uses per-CPU `channel_table[]` and `dmaengine_ref_count`; registration paths are `dma_async_device_register()/unregister()` and the devm wrappers; client-facing selection flows through `dma_request_chan*()`, `dma_get_slave_channel()`, `of_dma`/ACPI helpers, and optional router cleanup on release.
- Dependencies/integration/risk: this file is the integration hub every low-level driver plugs into; it owns channel sysfs devices, debugfs summaries, public/private channel accounting, and descriptor unmap pools used by async RAID paths; study risks center on lifetime rules (`client_count`, `privatecnt`, krefs, module refs), rebalance behavior under dynamic registration/unregistration, and the fact that many correctness guarantees depend on drivers providing the required prep/status/issue callbacks consistently.

## `sources/bpf-next/drivers/dma/dmaengine.h`
- Purpose: Private helper header for DMAengine drivers, not clients.
- Key symbols/config: inline cookie lifecycle (`dma_cookie_init()`, `dma_cookie_assign()`, `dma_cookie_complete()`, `dma_cookie_status()`), callback extraction/invocation helpers, residue/in-flight setters, and `dma_get_slave_channel()`/`dma_get_any_slave_channel()` declarations.
- Dependencies/integration/risk: heavily used by driver implementations in this manifest to standardize cookie progression and callback behavior; study note is that locking is explicitly the driver’s responsibility for cookie assignment/completion, so misuse here produces silent status corruption rather than compile-time errors.
