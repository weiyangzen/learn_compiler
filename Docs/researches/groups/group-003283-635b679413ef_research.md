## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_hipd.h`
Purpose: central private header for the `sym53c8xx_2` SCSI HBA driver. It defines compile-time limits, MMIO access macros, SCSI/script-facing data structures, DMA/addressing helpers, allocator interfaces, and the exported internal driver API.

Important symbols/configuration:
- Debug and behavior knobs: `DEBUG_*`, `DEBUG_FLAGS`, `sym_verbose`, `SYM_OPT_HANDLE_DEVICE_QUEUEING`, `SYM_OPT_LIMIT_COMMAND_REORDERING`.
- Hard limits derived from config macros: `SYM_CONF_MAX_TASK`, `SYM_CONF_MAX_TAG`, `SYM_CONF_MAX_QUEUE`, target/LUN caps, `NO_TAG`.
- Register access and ordering: `INB/OUTB/...`, `OUTL_DSP`, `OUTONB_STD`, `MEMORY_WRITE_BARRIER()`.
- Driver state enums/constants: `HS_*` CCB states, `SIR_*` software interrupt reasons, `XE_*` extended error bits, `NS_*` negotiation status.
- Core runtime structures: `sym_trans`, `sym_tcb[h]`, `sym_lcb[h]`, `sym_ccb[h]`, `sym_dsb`, `sym_hcb`.
- DMA-mode-dependent SG building: `sym_build_sge()` has distinct 32-bit, 40-bit, and segment-register-based 64-bit implementations.
- Memory-pool API and translation structures: `sym_m_pool`, `sym_m_vtob`, `__sym_calloc_dma`, `__vtobus`.

Dependencies:
- Linux MMIO/DMA APIs like `ioread*`, `iowrite*`, `dma_alloc_coherent`, `DMA_BIT_MASK`.
- Many opaque driver-local types/macros must come from other headers: `struct sym_reg`, `struct sym_tblmove`, firmware address structs, `MEMORY_WRITE_BARRIER`, `FE_LDSTR`, `cpu_to_scr/scr_to_cpu`, `SYM_HAVE_*`, `SYM_CONF_*`.

Integration role:
- Defines the ABI between C code and the controller’s SCRIPTS microcode. Many field offsets are explicitly constrained (`offset 0`, `< 256`, aligned bytes copied to scratch registers).
- Shapes controller lifetime: `sym_hcb` aggregates queues, firmware pointers, target tables, DMA state, and OS glue data.
- Exposes the internal function prototypes used by OS-specific glue and companion C files.

Risks:
- Very layout-sensitive: comments indicate offsets and alignment are semantically required by hardware/script code; any structure change can break runtime behavior.
- Heavy compile-time branching on `SYM_CONF_*`; configuration mismatches can silently alter queue sizes, DMA encoding, and script data-pointer semantics.
- `NO_TAG` is `256`, depending on `SYM_CONF_MAX_TAG_ORDER <= 8`; callers must not treat tag values as unrestricted bytes.
- Memory helpers assume cluster-sized allocations and a stable virtual-to-bus mapping model.

Study notes:
- Read this as the contract for the whole `sym53c8xx_2` driver.
- Trace `sym_ccb.phys` and `sym_hcb` first; they explain how command state is shared between host CPU and SCRIPTS engine.
- Pay attention to generic-vs-LOAD/STORE chips via `SYM_CONF_GENERIC_SUPPORT` and `FE_LDSTR`; that split affects data pointer handling.

## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_malloc.c`
Purpose: implements the driver’s private buddy-like allocator and DMA-aware pool management for `sym53c8xx_2`.

Important symbols/configuration:
- `___sym_malloc()` / `___sym_mfree()` implement power-of-two suballocation within `SYM_MEM_CLUSTER_SIZE` clusters using `mp->h[]` free lists.
- `__sym_calloc2()` zeroes allocations and optionally logs/warns; `__sym_mfree()` is the verbose wrapper.
- `mp0` is the default non-DMA pool backed by page allocation macros from `sym_hipd.h`.
- DMA pools are created per `m_pool_ident_t` using `___get_dma_pool()` / `___cre_dma_pool()`, with cluster-to-bus mappings tracked in `mp->vtob[]`.
- Public entry points: `__sym_calloc_dma()`, `__sym_mfree_dma()`, `__vtobus()`.

Dependencies:
- Types and helper macros from `sym_glue.h` / `sym_hipd.h`: `m_pool_p`, `m_vtob_p`, `SYM_MEM_*`, `VTOB_HASH_CODE`, `sym_m_get_dma_mem_cluster`, `sym_m_free_dma_mem_cluster`.
- Linux locking via `DEFINE_SPINLOCK` and `spin_lock_irqsave`.

Integration role:
- Supplies aligned, cluster-backed memory for script-visible/DMA-visible structures where natural alignment and stable bus translation matter.
- Supports multiple DMA constraint domains by segregating pools on `dev_dmat`.
- `__vtobus()` is the address translation path used by driver code when turning in-cluster virtual pointers into DMA addresses.

Risks:
- Allocator is simple and intentionally not fast; fragmentation or misuse of size arguments can break buddy merging.
- Correct free requires passing the same `size` class used at allocation time.
- `__vtobus()` panics if translation metadata is missing, so any lifetime bug in DMA pool bookkeeping is fatal.
- Global spinlock serializes all alloc/free/translation activity.

Study notes:
- The allocator’s main value is alignment and stable cluster ownership, not general-purpose efficiency.
- Pool teardown under `SYM_MEM_FREE_UNUSED` depends on `mp->nump`; track that counter when reviewing leak scenarios.
- Read alongside the pool definitions in `sym_hipd.h` to understand how non-DMA and DMA pools differ.

## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_misc.h`
Purpose: small utility header providing queue primitives, bitmap helpers, and a compile-time log2-roundup macro used by the Symbios driver.

Important symbols/configuration:
- Doubly-linked intrusive queue type `SYM_QUEHEAD` and helpers: `sym_que_init`, `sym_que_first/last`, `sym_insque_*`, `sym_remque_*`, `sym_que_splice`, `sym_que_move`, `sym_que_empty`.
- `sym_que_entry()` wraps `container_of`.
- Bit operations: `sym_set_bit`, `sym_clr_bit`, `sym_is_bit`.
- `_LGRU16_()` computes rounded-up base-2 log of a constant expression, used for table/hash sizing.

Dependencies:
- Requires `container_of`, `u32`, and standard kernel types/macros from included Linux headers elsewhere.
- `_LGRU16_()` is used in `sym_hipd.h` for `CCB_HASH_CODE`.

Integration role:
- Queue helpers underpin free/busy/completion queues in `sym_hcb`, plus optional per-LUN queues.
- `_LGRU16_()` supports script/hash layout calculations without runtime cost.

Risks:
- No internal locking; callers must provide synchronization.
- Queue helpers assume elements are correctly initialized and not doubly linked elsewhere.
- Bit helpers operate on `u32` arrays only.

Study notes:
- This is infrastructure, but it matters because many higher-level driver structures embed `SYM_QUEHEAD`.
- The splice/move helpers are useful for understanding how busy and completion queues may be batch-manipulated.

## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_nvram.c`
Purpose: reads adapter NVRAM / firmware configuration and applies it to host/target settings for the Symbios/Tekram driver family.

Important symbols/configuration:
- Setup functions: `sym_nvram_setup_host()` and `sym_nvram_setup_target()` map NVRAM fields into `sym_hcb`/`sym_tcb`.
- Vendor-specific decoders: `sym_Symbios_setup_target()`, `sym_Tekram_setup_target()`.
- EEPROM bit-banging for 24C16 (`S24C16_*`) over GPIO and 93C46 (`T93C46_*`) for Tekram devices.
- Validators: `sym_read_Symbios_nvram()` checks trailer, byte count, checksum; `sym_read_Tekram_nvram()` chooses EEPROM type by PCI device and verifies a 16-bit checksum.
- Top-level selectors: `sym_read_nvram()` and `sym_nvram_type()`.

Dependencies:
- `sym_glue.h`, `sym_nvram.h`, low-level register macros like `OUTB/INB`, `udelay()`.
- PCI device IDs and, conditionally, PA-RISC PDC firmware hooks.
- Structure/flag definitions from `sym_nvram.h`.

Integration role:
- Feeds persistent adapter policy into runtime fields such as host ID, sync period, bus width, queue tags, scan order, and bus reset avoidance.
- Encapsulates vendor-specific storage formats so the rest of the driver sees normalized `sym_nvram` data.

Risks:
- Hardware-facing GPIO toggling is timing-sensitive and depends on current controller GPIO register contents being restored correctly.
- `sym_write_S24C16_nvram()` appears to use loop variable `y` without a visible declaration in the provided snippet; that would be a build issue if write support is enabled.
- Tekram target parsing and checksum rules are vendor-specific and easy to misread.
- Eventual runtime behavior depends on silent defaults when reads or checksum validation fail.

Study notes:
- The read paths are more important than the setup helpers; they show how the driver autodetects multiple EEPROM protocols on shared GPIO hardware.
- The normalization boundary is `struct sym_nvram`: raw format parsing stays here, policy application happens via the setup functions.

## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_nvram.h`
Purpose: declares the on-media layout for supported Symbios and Tekram NVRAM formats and the external NVRAM API.

Important symbols/configuration:
- `struct Symbios_nvram` defines the 368-byte layout, including host flags, per-target configuration, and SCAM tables.
- `struct Tekram_nvram` defines the 64-byte layout with per-target flags and host options.
- Format constants and bitfields: `SYMBIOS_*`, `TEKRAM_*`, address constants `SYMBIOS_NVRAM_ADDRESS`, `TEKRAM_*_NVRAM_ADDRESS`.
- Union wrapper `struct sym_nvram` with type tags `SYM_SYMBIOS_NVRAM`, `SYM_TEKRAM_NVRAM`, `SYM_PARISC_PDC`.
- Conditional API declarations depending on `SYM_CONF_NVRAM_SUPPORT`.

Dependencies:
- Includes `sym53c8xx.h` for common driver definitions and config macros.
- Optional `struct pdc_initiator` support on PA-RISC.

Integration role:
- Serves as the schema for `sym_nvram.c` parsing/validation and the config source for `sym_nvram_setup_host/target()`.
- The conditional inline stubs allow building the driver without NVRAM support.

Risks:
- Layouts are raw firmware/EEPROM formats, so packing and field sizes matter semantically even without explicit `__packed`.
- The disabled-support stub for `sym_nvram_setup_target` has a different signature than the enabled prototype in the snippet; that mismatch is notable if callers are compiled under both configurations.
- Several bit definitions reuse positions or have ambiguous comments (`SYMBIOS_NO_NVRAM` marked `???`).

Study notes:
- Treat this as a wire-format/schema header, not just constants.
- Cross-reference flags here with the policy translation in `sym_nvram.c` to see which stored settings actually affect runtime.

## `sources/bpf-next/drivers/scsi/virtio_scsi.c`
Purpose: Linux virtio SCSI host driver implementing request submission, event handling, error handling, queue mapping, and device lifecycle for a virtio-backed SCSI HBA.

Important symbols/configuration:
- Core state: `struct virtio_scsi`, `struct virtio_scsi_vq`, `struct virtio_scsi_cmd`, event work wrapper `virtio_scsi_event_node`.
- Queue completion path: `virtscsi_vq_done()`, `virtscsi_req_done()`, `virtscsi_complete_cmd()`.
- Submission path: `__virtscsi_add_cmd()`, `virtscsi_add_cmd()`, `virtio_scsi_init_hdr[_pi]()`, `virtscsi_queuecommand()`.
- Error handling: `virtscsi_tmf()`, `virtscsi_abort()`, `virtscsi_device_reset()`, timeout policy `virtscsi_eh_timed_out()`.
- Event/hotplug handling: `virtscsi_handle_event()`, `virtscsi_handle_transport_reset()`, `virtscsi_handle_param_change()`, `virtscsi_rescan_hotunplug()`.
- Init/probe/remove: `virtscsi_init()`, `virtscsi_probe()`, `virtscsi_remove()`, PM `freeze/restore`.
- Module-global tunable: `virtscsi_poll_queues`.

Dependencies:
- Virtio core (`virtqueue_*`, `virtio_find_vqs`, config reads/writes).
- SCSI midlayer (`scsi_host_alloc`, `scsi_done`, queue depth, scan/add/remove device, integrity support).
- Block MQ and optional T10 PI support.

Integration role:
- Bridges SCSI commands to virtio request/control/event virtqueues.
- Exposes a `scsi_host_template` with blk-mq polling, queue mapping, and task-management operations.
- Uses module init to create a slab cache and mempool for TMF/control commands.

Risks:
- Queueing/completion rely on correct scatterlist ordering, especially with protection information SGs.
- Event processing mixes IRQ context completion with deferred work and resubmission of event buffers; shutdown correctness depends on `stop_events` and `cancel_work_sync`.
- `virtqueue_get_buf` completion handling assumes the host always returns responses matching issued commands.
- Poll queue count is runtime configurable; queue topology and CPU mapping depend on both host config and module parameter.

Study notes:
- The critical flow is `queuecommand -> virtqueue -> req_done -> complete_cmd`.
- Read `virtscsi_probe()` together with `virtscsi_init()` to understand how queue counts, `nr_maps`, and host limits are derived from device config.
- Error recovery is spec-driven TMF plus an explicit one-shot poll of request queues.

## `sources/bpf-next/drivers/scsi/vmw_pvscsi.c`
Purpose: Linux driver for VMware’s paravirtual SCSI controller, using shared rings plus MMIO commands/interrupts to communicate with the hypervisor.

Important symbols/configuration:
- Main state: `struct pvscsi_adapter`, per-command `struct pvscsi_ctx`, private SG container `struct pvscsi_sg_list`.
- MMIO helpers: `pvscsi_reg_read/write()`, `pvscsi_write_cmd_desc()`, `pvscsi_kick_*()`.
- Ring management: `pvscsi_allocate_rings()`, `pvscsi_setup_all_rings()`, `pvscsi_process_completion_ring()`, `pvscsi_process_msg_ring()`.
- Request lifecycle: `pvscsi_acquire_context()`, `pvscsi_queue_ring()`, `pvscsi_map_buffers()`, `pvscsi_complete_request()`, `pvscsi_release_context()`.
- Error handling and resets: `pvscsi_abort()`, `pvscsi_host_reset()`, `pvscsi_bus_reset()`, `pvscsi_device_reset()`, `pvscsi_reset_all()`.
- Probe/remove/shutdown: `pvscsi_probe()`, `pvscsi_remove()`, `pvscsi_shutdown()`.
- Module parameters: ring sizing, `cmd_per_lun`, MSI/MSI-X toggles, msg ring use, request-threshold coalescing.

Dependencies:
- PCI, DMA mapping/coherent allocation, Linux workqueues, SCSI host layer.
- Hardware ABI from `vmw_pvscsi.h`.

Integration role:
- Implements the guest-side half of VMware’s ring-based SCSI transport.
- Uses command descriptors for setup/reset/abort/config while normal I/O flows through request/completion rings.
- Supports optional message ring for hotplug-style events and optional driver-based request coalescing.

Risks:
- Ring indices and barriers are correctness-critical; completion/message processing assumes x86 strong ordering and only uses compiler `barrier()`.
- `pvscsi_probe()` error paths look fragile: `out_release_resources_and_disable` calls IRQ shutdown/resource release even when IRQs or host allocations may not yet exist.
- `pvscsi_allocate_rings()` can partially allocate multiple DMA regions; correctness depends on later cleanup.
- Abort/reset paths intentionally break normal context-to-request flow and must avoid later ring reuse races.

Study notes:
- Start with `pvscsi_queue_lck() -> pvscsi_queue_ring() -> pvscsi_kick_io()` and then `pvscsi_process_completion_ring()`.
- The distinction between control MMIO commands and shared-memory rings is the core architectural split.
- Message ring support is optional and dynamically probed.

## `sources/bpf-next/drivers/scsi/vmw_pvscsi.h`
Purpose: hardware/ABI header for VMware PVSCSI, defining registers, commands, ring descriptors, config pages, interrupts, and driver-visible constants.

Important symbols/configuration:
- Register offsets: `enum PVSCSIRegOffset`.
- Command opcodes and descriptors: `enum PVSCSICommands`, `PVSCSICmdDesc*`.
- Ring/message/config structures: `PVSCSIRingsState`, `PVSCSIRingReqDesc`, `PVSCSIRingCmpDesc`, `PVSCSIRingMsgDesc`, `PVSCSIConfigPageController`.
- SG ABI: `PVSCSISGElement` and `PVSCSI_FLAG_CMD_*`.
- Interrupt masks and MMIO layout sizing: `PVSCSI_INTR_*`, `PVSCSI_MEM_SPACE_*`.
- Driver constants: `PVSCSI_DRIVER_VERSION_STRING`, queue/ring maxima, `PCI_DEVICE_ID_VMWARE_PVSCSI`.

Dependencies:
- Linux integer types and `PAGE_SIZE`.
- Consumed directly by `vmw_pvscsi.c`.

Integration role:
- Defines the exact shared-memory and MMIO contract between guest driver and VMware virtual device.
- Size/alignment-sensitive `__packed` structs make this effectively the device ABI.

Risks:
- `MASK(n)` uses `(1 << (n))`; callers must avoid overflow-sized `n`.
- Descriptor comments note constraints not enforced by type system, such as nonzero context values and power-of-two page counts.
- Any struct layout drift would break hypervisor communication.

Study notes:
- Read comments closely; they contain behavioral rules beyond field definitions.
- This file is the authoritative spec for the ring protocol as implemented by the Linux driver.

## `sources/bpf-next/drivers/scsi/wd33c93.c`
Purpose: generic Linux SCSI driver core for WD33C93-family controllers, handling queueing, selection/reselection, sync negotiation, DMA/PIO data movement, interrupts, reset/abort, and runtime tuning.

Important symbols/configuration:
- Low-level chip access helpers: `read_wd33c93*`, `write_wd33c93*`, `write_wd33c93_cmd`, `write_wd33c93_cdb`.
- Sync negotiation utilities: `round_period()`, `calc_sync_xfer()`, `calc_sync_msg()`, `calc_sx_table()`, `set_clk_freq()`.
- Main execution path: `wd33c93_queuecommand_lck()`, `wd33c93_execute()`, `transfer_bytes()`, `transfer_pio()`, `wd33c93_intr()`.
- Recovery: `reset_wd33c93()`, `wd33c93_host_reset()`, `wd33c93_abort()`.
- Setup/runtime config: `wd33c93_setup()`, `check_setup_args()`, `wd33c93_init()`, procfs writers/readers.
- Runtime queue/state uses `host_scribble` and `scsi_cmd_priv()` (`WD33C93_scsi_pointer`) as command-private storage.

Dependencies:
- Linux SCSI core, IRQ/DMA hooks supplied by board-specific frontends via `dma_setup_t` / `dma_stop_t`.
- Controller definitions and hostdata structure from `wd33c93.h`.

Integration role:
- This is a reusable protocol engine for multiple boards that expose WD33C93 hardware differently.
- Board-specific drivers provide register addresses and DMA callbacks; this file handles SCSI protocol/state machine on top.

Risks:
- Highly stateful interrupt-driven logic with many controller-specific status cases; hard to validate by inspection.
- Uses linked lists via `host_scribble` and reuses `struct scsi_pointer` fields as persistent scratch state across disconnect/reselect.
- Several paths deliberately re-enable interrupts or drop locks around `scsi_done()`, so queue/reselect races are part of the design.
- Abort path is explicitly weak for disconnected commands and punts failures upward.

Study notes:
- The key mental model is the hostdata state machine: `input_Q`, `selecting`, `connected`, `disconnected_Q`, plus `state` and `dma`.
- Read `wd33c93_execute()` and `wd33c93_intr()` together; most behavior is split between command launch and interrupt continuation.
- Sync negotiation logic is intertwined with message handling and per-target `sync_stat[]`.

## `sources/bpf-next/drivers/scsi/wd33c93.h`
Purpose: register/command/constants header and host-private state definition for the WD33C93 driver core.

Important symbols/configuration:
- Register addresses, command opcodes, auxiliary/status bits, SCSI phase constants, controller interrupt/status codes.
- Clock/control/sync-related constants: `WD33C93_FS_*`, `CTRL_*`, `TIMEOUT_PERIOD_VALUE`, `STR_FSS`.
- Host-private types: `wd33c93_regs`, DMA callback typedefs, `struct sx_period`, `struct WD33C93_hostdata`.
- Runtime enums encoded as macros: chip type, connection state, DMA state, “level2” mode, disconnect policy, debug flags, sync negotiation states, proc output flags.
- Inline accessor `WD33C93_scsi_pointer()` maps `scsi_cmd_priv()` to the driver’s use of `struct scsi_pointer`.

Dependencies:
- Linux types, SCSI types, `seq_file`, `PAGE_SIZE`-style environment from includers.
- Consumed directly by `wd33c93.c` and board-specific wrappers.

Integration role:
- Defines both the hardware programming model and the shared per-host software state used by the generic WD33C93 engine.
- Exposes public entry points (`wd33c93_init`, `wd33c93_abort`, `wd33c93_queuecommand`, etc.) for host drivers.

Risks:
- Many feature/debug knobs are compile-time macros (`PROC_INTERFACE`, `SYNC_DEBUG`, `DEBUGGING_ON`), so behavior changes materially by build.
- `volatile struct scsi_cmnd *` queue pointers reflect asynchronous hardware-driven flow but not full memory-order semantics.
- `struct WD33C93_hostdata` is large and semantically dense; misuse of any field can desynchronize protocol handling.

Study notes:
- This file is split between hardware register spec and driver state schema.
- Review macro groups alongside the interrupt switch cases in `wd33c93.c`; names map directly to control-flow decisions there.
