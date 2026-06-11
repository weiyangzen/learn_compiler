## `sources/bpf-next/drivers/scsi/mesh.c`

- Purpose: legacy low-level SCSI host driver for PowerMac MESH hardware paired with DBDMA. It owns controller init/reset, command queueing, SCSI phase transitions, DMA programming, interrupt handling, suspend/resume, and macio device lifecycle.
- Important symbols/configuration: module params `sync_rate`, `sync_targets`, `resel_targets`, `debug_targets`, `init_reset_delay` control sync negotiation, disconnect/reselect policy, debug logging, and initial bus reset timing. Core state lives in `struct mesh_state` and per-target state in `struct mesh_target`; the driver state machine is split across `enum mesh_phase`, `enum msg_phase`, and `enum sdtr_phase`.
- Command/data path: `mesh_queue_lck()` appends `scsi_cmnd` requests, `mesh_start()` selects a runnable command with no active per-target request, `mesh_start_cmd()` begins arbitration/selection, `start_phase()` emits the next hardware sequence, `cmd_complete()` advances normal completions, and `phase_mismatch()` retargets execution when the device changes SCSI phase. DMA setup/teardown is handled by `set_dma_cmds()` and `halt_dma()`.
- Dependencies: Linux SCSI midlayer (`Scsi_Host`, `scsi_cmnd`, `scsi_done`, SG helpers, EH callbacks), macio/PowerMac platform support (`macio_dev`, OF properties, `pmac_call_feature`), PPC MMIO and DBDMA helpers (`out_8`, `in_8`, `out_le32`, `virt_to_phys`, `dma_alloc_coherent`), plus register/bit definitions from `mesh.h`.
- Integration role: exposes a `scsi_host_template` with queuecommand and error-handling hooks, registers as a `macio_driver`, maps two BAR-like resources (MESH regs + DMA regs), allocates a coherent DBDMA command list, and scans the SCSI bus via `scsi_add_host()`/`scsi_scan_host()`.
- Risks: the file documents silicon/driver quirks and compensating races around arbitration and reselection; error paths are intricate and stateful, especially around `ERR_SEQERR`, `EXC_PHASEMM`, and disconnect/reselect flows. `virt_to_phys(ms->dma_cmds)` is written to the DMA engine even though a DMA bus address is tracked separately; in non-identity DMA setups that would be suspicious. DMA segment handling hard-panics on SG elements `>= 64k`, uses a static fallback buffer for overruns/no-buffer cases, and relies heavily on precise `data_ptr` accounting.
- Study notes: focus first on the state transitions among `mesh_start_cmd()`, `start_phase()`, `cmd_complete()`, `phase_mismatch()`, `handle_error()`, and `reselected()`. The debug hooks (`dlog`, `dumplog`, `dumpslog`) are useful because the behavioral complexity is mostly in transient bus protocol state rather than data structure depth.

## `sources/bpf-next/drivers/scsi/mesh.h`

- Purpose: hardware/ABI definition header for the MESH controller and the per-command private payload used by `mesh.c`.
- Important symbols/configuration: `struct mesh_cmd_priv` stores residual/message/status per `scsi_cmnd`, accessed through `mesh_priv()`. `struct mesh_regs` is the MMIO register layout with 16-byte spacing/padding between byte-wide registers, so field order is hardware-significant.
- Hardware protocol definitions: the header defines sequence opcodes (`SEQ_*`), SCSI bus signal bits (`BS0_*`, `BS1_*`), decoded bus phases (`BP_*`), exception/error/interrupt bits (`EXC_*`, `ERR_*`, `INT_*`), and sync negotiation packing (`SYNC_OFF`, `SYNC_PER`, `SYNC_PARAMS`, `ASYNC_PARAMS`).
- Dependencies: assumes Linux SCSI types are available before inclusion because `mesh_priv()` references `struct scsi_cmnd`/`scsi_cmd_priv()`. MMIO users in `mesh.c` depend on this layout being exact.
- Integration role: this file is the contract between the driver logic and the chip; any register definition mistake would corrupt command sequencing, interrupt clearing, or DMA/data-phase control.
- Risks: the padded register struct is ABI-critical and architecture-sensitive; accidental packing/alignment changes would break hardware access. `ASYNC_PARAMS` is encoded as a literal magic value rather than via `SYNC_PARAMS()`, so readers need the surrounding comment to understand why.
- Study notes: read this alongside `mesh_start_cmd()`, `start_phase()`, and `phase_mismatch()` in `mesh.c`; those functions are effectively a software interpreter over these register bits.

## `sources/bpf-next/drivers/scsi/mpi3mr/Kconfig`

- Purpose: build-time configuration entry for the Broadcom MPI3 storage controller driver.
- Important symbols/configuration: defines `CONFIG_SCSI_MPI3MR` as a `tristate`, gated by `PCI && SCSI`, and selects `BLK_DEV_BSGLIB` plus `SCSI_SAS_ATTRS`.
- Dependencies: ties the driver to the PCI subsystem and SCSI core; the selected symbols imply block SG helper usage and SAS transport/sysfs attribute exposure in the implementation.
- Integration role: this is the user/kernel-config entry point that determines whether `drivers/scsi/mpi3mr/` is built into the kernel or as a module.
- Risks: there are no version or platform constraints beyond `PCI && SCSI`, so compatibility assumptions must be enforced in probe-time code elsewhere.
- Study notes: use this together with the local `Makefile` to identify the compilation unit boundary for the driver.

## `sources/bpf-next/drivers/scsi/mpi3mr/Makefile`

- Purpose: object composition for the `mpi3mr` driver.
- Important symbols/configuration: `obj-$(CONFIG_SCSI_MPI3MR) += mpi3mr.o` builds a composite object from `mpi3mr_os.o`, `mpi3mr_fw.o`, `mpi3mr_app.o`, and `mpi3mr_transport.o`.
- Dependencies: directly coupled to `CONFIG_SCSI_MPI3MR` from `Kconfig`; the split suggests OS glue, firmware interaction, application/management logic, and transport integration are separated across source files.
- Integration role: establishes the link-unit structure for the driver and therefore where shared internal symbols are expected to resolve.
- Risks: none visible here beyond ordinary object-list maintenance; missing source files or wrong order would fail at build/link time.
- Study notes: for future code reading, this file gives the minimum map of the driver’s internal module boundaries even without seeing the `.c` sources.

## `sources/bpf-next/drivers/scsi/mpi3mr/mpi/mpi30_cnfg.h`

- Purpose: protocol/header definition file for MPI3 configuration pages. It encodes page types/actions/address forms plus an extensive set of on-wire structs and bitfields for manufacturing, IO unit, IOC, driver, security, SAS, PCIe, enclosure, and device pages.
- Important symbols/configuration: `struct mpi3_config_request` and `struct mpi3_config_page_header` are the central request/header ABI. The many `MPI3_CONFIG_PAGETYPE_*`, `MPI3_CONFIG_ACTION_*`, and `*_PGAD_*` macros define how callers identify page classes and address specific instances. Most page structs use fixed-width little-endian fields and variable-length tails controlled by local `*_MAX` macros.
- Dependencies: relies on MPI core types not shown here, notably `union mpi3_sge_union` and `union mpi3_version_union`, and on Linux endianness types (`__le16`, `__le32`, `__le64`). Consumer code must include the companion MPI headers to get full type closure.
- Integration role: this is binary-contract material between driver and firmware. Any config-page read/write path in `mpi3mr` will marshal these exact layouts, and tooling/firmware-upgrade/debug utilities can parse the same definitions.
- Risks: ABI sensitivity is high. Flexible/templated pages are represented by compile-time maxima like `MPI3_MAN5_PHY_MAX`, `MPI3_IOUNIT11_PROFILE_MAX`, etc.; code that treats those as real hardware limits rather than header placeholders can mis-size allocations or mis-parse firmware data. There are some visible maintenance hazards such as duplicated macro definitions (`MPI3_MAN9_MIN_EXPANDERS`/`MAX_EXPANDERS`) and dense literal bit encodings that are easy to misuse.
- Study notes: start from `mpi3_config_request`, then group the pages by domain: manufacturing pages (`mpi3_man_page*`) describe board/platform inventory; IO unit/IOC/driver pages describe controller runtime policy; SAS/PCIe/device/enclosure pages describe discovered topology and capabilities. The header is best read as a schema catalog, not executable logic.

## `sources/bpf-next/drivers/scsi/mpi3mr/mpi/mpi30_image.h`

- Purpose: firmware image/container schema for MPI3 devices, covering component image headers, manifests, supported-device tables, encrypted-hash metadata, and auxiliary-processor images.
- Important symbols/configuration: `struct mpi3_component_image_header` is the main image header ABI with signatures, offsets, sizes, flags, versioning, hash exclusions, and chained-header support. `union mpi3_ci_manifest` multiplexes normal CI manifests and secure-boot manifests. `struct mpi3_extended_image_header` describes secondary image sections by type.
- Dependencies: uses `union mpi3_version_union` and little-endian scalar types from shared MPI headers. Firmware-update or validation code elsewhere must interpret these offsets and flags exactly.
- Integration role: this header is the basis for firmware packaging, compatibility checks, secure-boot validation, and parsing of multi-image flash layouts. The `supported_device`, encrypted hash, and diag authorization structures suggest the driver/firmware ecosystem supports product filtering and authenticated diagnostics.
- Risks: nearly everything is offset-based and format-version-sensitive, so bounds checking and integer validation are critical in consumers. There are several typo-like macro names (`MPI3_IMAGE_HASH_EXCUSION_NUM`, `ENVIROMENT`) that probably persist for compatibility; they are easy to mirror incorrectly in new code. Flexible-array structures (`manifest_elements[]`, `diagnostic_token[]`, variable public keys/signatures) make parser robustness especially important.
- Study notes: read the file as a flash-image schema. The top-level flow is component image header -> manifest(s) -> optional extended image sections. Security-related fields worth special attention are the certificate-chain/key-selection flags, `package_security_version`, and the newer ML-DSA algorithm IDs.

## `sources/bpf-next/drivers/scsi/mpi3mr/mpi/mpi30_init.h`

- Purpose: MPI3 SCSI I/O and task-management request/reply ABI definitions.
- Important symbols/configuration: `struct mpi3_scsi_io_request` is the command submission frame with host tag, device handle, flags, LUN, embedded/indirect CDB representation, and four SGL slots. `struct mpi3_scsi_io_reply` reports IOC status, SCSI status/state, transfer/sense counts, task tag, and EEDP/PI observation fields. `union mpi3_scsi_io_cdb_union` supports normal 32-byte CDBs, EEDP-tagged CDBs, or SGE-based external CDB storage.
- Dependencies: depends on shared MPI scatter-gather types (`struct mpi3_sge_common`, `union mpi3_sge_union`) and Linux endian types. It is the transport-layer contract likely consumed by `mpi3mr_fw.o` or equivalent request-building code.
- Integration role: this header defines the wire format for the driver’s primary I/O path and task management operations. Macros such as `MPI3_SCSIIO_FLAGS_DATADIRECTION_*`, `MPI3_SCSIIO_FLAGS_LARGE_CDB_*`, and `MPI3_SCSIIO_MSGFLAGS_METASGL_VALID` are the policy knobs request builders must set correctly for firmware interpretation.
- Risks: flag packing is dense and overlapping, so incorrect masking/shifting can silently misroute I/O semantics. Large CDB handling has three modes (`<=16`, `>16`, separate buffer`), and protection-information fields in `mpi3_scsi_io_cdb_eedp32`/reply EEDP observations add another correctness dimension. The request embeds only four SGL entries, implying chaining or alternate SGL handling must exist elsewhere.
- Study notes: focus on how request builders choose between inline CDB, separate buffer, and metadata SGL. On the reply side, `scsi_status`, `scsi_state`, `response_data`, and `ioc_status` must be interpreted together; none alone is sufficient for completion semantics.
