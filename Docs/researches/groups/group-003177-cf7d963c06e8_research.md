## `sources/bpf-next/drivers/scsi/aic94xx/aic94xx_sds.c`
- Purpose: hardware-side persistence layer for Adaptec aic94xx, covering OCM discovery/init and flash discovery/read/write/erase, then projecting that data into `asd_ha_struct.hw_prof`.
- Important symbols: packed OCM directory structs (`asd_ocm_dir`, `asd_ocm_dir_ent`), flash directory/manufacturing structs (`asd_flash_dir`, `asd_manuf_sec`, `asd_manuf_phy_param`, `asd_ctrla_phy_settings`), and helpers such as `asd_read_ocm()`, `asd_read_flash()`, `asd_write_flash_seg()`, `asd_check_flash_type()`.
- Dependencies: heavy reliance on register/MMIO helpers from `aic94xx_reg.h`/driver core (`asd_read_reg_*`, `asd_write_reg_*`, `asd_read_ocm_byte`, `asd_write_ocm_dword`), PCI config-space access, endian helpers, kernel allocators, and hardware profile fields under `asd_ha->hw_prof`.
- Integration role: boot-time capability discovery. OCM parsing supplies BIOS and UE metadata; flash parsing supplies SAS address, board serial, PHY enablement/default tuning, and CTRL-A PHY settings that later sequencer and PHY setup code consume.
- Risks: structure parsing trusts firmware/flash layout and uses flexible linked offsets with minimal bounds validation; checksum failure in `asd_validate_ms()` only logs and still returns success; several defaults are synthesized silently when sections are missing; some raw casts (`*(u64 *)pe->sas_addr`) assume alignment/endianness properties.
- Study notes: follow the flow `asd_read_ocm()` -> `asd_get_bios_chim()` and `asd_read_flash()` -> `asd_process_ms()` -> `asd_process_ctrl_a_user()`. The flash programming path is separate and keyed by `FLASH_METHOD_A/B`, with device ID probing deciding unlock/write/erase command sequences.

## `sources/bpf-next/drivers/scsi/aic94xx/aic94xx_sds.h`
- Purpose: public constants and prototypes for the shared-data/flash support code.
- Important symbols: flash method enum, manufacturer/device IDs, DQ status-bit masks, erase/write timing constants, sector geometry, error/status codes (`FAIL_*`, `FLASH_OK`), and firmware image metadata structs (`controller_id`, `image_info`, `bios_file_header`).
- Dependencies: expects `struct asd_ha_struct` from the main driver headers; consumers are the flash/OCM implementation and any firmware-update path.
- Integration role: ABI-like contract for flash identification and update helpers, plus on-disk BIOS image header layout.
- Risks: error codes are driver-private integers, not standard `-errno`; packed file header fields imply strict layout coupling to external image producers.
- Study notes: this header is mostly protocol/constants; the interesting behavior lives in `aic94xx_sds.c`.

## `sources/bpf-next/drivers/scsi/aic94xx/aic94xx_seq.c`
- Purpose: loads sequencer firmware, downloads/verifies central/link sequencer microcode, initializes sequencer scratch/CIO/DDB/SCB memory, and starts runtime sequencers.
- Important symbols: global firmware state (`sequencer_fw`, `cseq_vecs`, `lseq_vecs`, `cseq_code`, `lseq_code`), pause/unpause helpers, `asd_download_seq()`, `asd_request_firmware()`, `asd_init_seqs()`, `asd_start_seqs()`, and `asd_update_port_links()`.
- Dependencies: Linux firmware API, PCI naming/logging, DMA-coherent allocation helpers, many register macros from `aic94xx_reg.h`, host profile fields populated by SDS/flash parsing, and sequencer memory helpers like `asd_scbsite_write_*`/`asd_ddbsite_write_*`.
- Integration role: this is the transition from static hardware profile into runnable firmware state. It consumes enabled PHY masks/SAS addresses and programs both code RAM and large swaths of scratch/register state expected by the embedded sequencers.
- Risks: extensive hardware magic values and register choreography; many init paths assume enabled PHYs and precomputed limits are sane; firmware checksum/version validation is narrow and any malformed offsets could misindex the firmware blob; global static firmware/code pointers mean shared process-wide state across adapters.
- Study notes: the file splits cleanly into four phases: pause/unpause, code download/verification, scratch/register init, then firmware file parsing. `asd_seq_setup_seqs()` is the key hub for initialization order, and `asd_update_port_links()` is the main steady-state mutator after startup.

## `sources/bpf-next/drivers/scsi/aic94xx/aic94xx_seq.h`
- Purpose: minimal public interface for sequencer support plus firmware file header layout.
- Important symbols: vector counts (`CSEQ_NUM_VECS`, `LSEQ_NUM_VECS`), firmware filename/version major, packed `sequencer_file_header`, exported entry points `asd_init_seqs()`, `asd_start_seqs()`, `asd_release_firmware()`, `asd_update_port_links()`.
- Dependencies: kernel build context and driver-local `asd_ha_struct` / `asd_phy`.
- Integration role: defines the loader contract between the sequencer blob and driver, especially offsets/sizes and idle-loop/mode2 entry addresses.
- Risks: header layout is part of the firmware binary ABI; changing field sizes/order would break runtime loading.
- Study notes: pair this with `asd_request_firmware()` in `aic94xx_seq.c` to understand how each header field is consumed.

## `sources/bpf-next/drivers/scsi/aic94xx/aic94xx_task.c`
- Purpose: builds executable SCBs for SAS tasks (ATA/STP, SMP, SSP), handles DMA mapping/unmapping, and completes tasks from done-list status.
- Important symbols: `asd_map_scatterlist()`, `asd_unmap_scatterlist()`, protocol-specific builders/unbuilders (`asd_build_ata_ascb`, `asd_build_smp_ascb`, `asd_build_ssp_ascb`), completion path `asd_task_tasklet_complete()`, and queue accounting via `asd_can_queue()` / `asd_can_dequeue()`.
- Dependencies: SAS core task model (`struct sas_task`, task status enums, protocol helpers), DMA API, SG iteration macros, `asd_ascb` allocation/posting helpers, and driver SCB layout definitions from included headers.
- Integration role: main outbound I/O submission layer from libsas into aic94xx sequencer commands, plus inbound translation from hardware done-list opcodes back into libsas task status.
- Risks: SMP path does not check `dma_map_sg()` failures; STP assumes libata pre-mapped SGs; the multi-SG handling uses a split inline/external SG list format that is easy to misread; completion opcode mapping is dense and fallback behavior for unknown codes is mostly logging.
- Study notes: follow `asd_execute_task()` end-to-end. The data path is protocol builder -> `asd_post_ascb_list()` -> tasklet completion -> protocol unbuilder. `data_dir_flags[]` is the shared mapping between Linux DMA direction and on-wire SCB flags.

## `sources/bpf-next/drivers/scsi/aic94xx/aic94xx_tmf.c`
- Purpose: implements task management and nexus-clear flows for aic94xx, including internal timer-backed command posting, abort-task, clear-nexus, LU reset, abort/clear task set, and query task.
- Important symbols: `asd_enqueue_internal()`, `asd_clear_nexus_*()` family, `asd_abort_task()`, `asd_initiate_ssp_tmf()`, `asd_query_task()`, and the local `tasklet_completion_status` structure used to shuttle completion state across synchronous waits.
- Dependencies: same ASCB/SCB infrastructure as task submission, Linux timers/completions, SAS TMF response codes, local PHY reset support via `sas_phy_reset()`, and done-list opcode decoding.
- Integration role: error-recovery/control plane for outstanding I/O. It synchronously waits for internal management SCBs and coordinates with normal task completion using shared `task_state_flags` and `completion` pointers inside active ASCBs.
- Risks: concurrency is subtle because TMF code races normal completion, timer expiry, and cleanup; several paths reuse `task->lldd_task` state after waits; many decisions hinge on done-list opcodes rather than richer context; synchronous waits can fail into partially suspended nexus states.
- Study notes: `asd_abort_task()` is the most important function to read carefully. It first tries an SSP ABORT TASK TMF, then may fall back to clear-nexus by tag or transaction context, and finally reasons about whether the original task already completed.

## `sources/bpf-next/drivers/scsi/am53c974.c`
- Purpose: PCI glue driver for AMD am53c974/Tekram DC390-class ESP SCSI HBAs, implementing register access, DMA engine control, EEPROM probing, PCI probe/remove, and handing generic SCSI/ESP logic off to `esp_scsi`.
- Important symbols: DMA register/bit definitions, `pci_esp_priv`, ESP ops table `pci_esp_ops`, DMA helpers (`pci_esp_send_dma_cmd`, `pci_esp_dma_drain`, `pci_esp_dma_length_limit`), EEPROM readers (`dc390_read_eeprom`, `dc390_check_eeprom`), and `pci_esp_probe_one()`.
- Dependencies: PCI core, DMA API, IRQ registration, `esp_scsi.h` abstractions (`struct esp`, `scsi_esp_register`, `scsi_esp_intr`), and direct PCI config-space bit-banging for EEPROM access.
- Integration role: hardware-specific backend below the generic NCR53C9x/ESP midlayer. It supplies register semantics, DMA behavior, and host configuration sourced from the Tekram EEPROM.
- Risks: EEPROM bit-banging uses magic config offsets/timing; DMA blast residual handling is explicitly marked untested; `pci_esp_dma_length_limit()` enforces 16/24-bit windows and boundary avoidance, so large transfers are hardware-fragmented; reset DMA hook is effectively a stub.
- Study notes: focus on the `esp_driver_ops` contract: that is the boundary between this file and the generic ESP core. The FENAB module parameter materially changes DMA limits by enabling 24-bit transfer counts.

## `sources/bpf-next/drivers/scsi/arcmsr/Makefile`
- Purpose: kernel build glue for the Areca RAID SCSI driver.
- Important symbols/configuration: builds `arcmsr.o` from `arcmsr_attr.o` and `arcmsr_hba.o`; gated by `CONFIG_SCSI_ARCMSR`.
- Dependencies: standard kbuild object composition.
- Integration role: shows that `arcmsr_attr.c` is only the sysfs/support half and the main hardware logic lives in `arcmsr_hba.o` (not provided here).
- Risks: none in behavior; only relevant as build composition metadata.
- Study notes: useful for scoping this subset: header plus sysfs code are only part of the full driver.

## `sources/bpf-next/drivers/scsi/arcmsr/arcmsr.h`
- Purpose: primary hardware/protocol header for the Areca RAID driver, defining command formats, message/control codes, adapter variants, MMIO register blocks, DMA SG formats, and the core adapter/CCB structures.
- Important symbols: driver limits/version constants, firmware messaging structs (`CMD_MESSAGE`, `QBUFFER`, `FIRMWARE_INFO`), SG entry layouts (`SG32ENTRY`, `SG64ENTRY`), adapter-type-specific message unit structs (`MessageUnit_A`..`F`), `AdapterControlBlock`, `CommandControlBlock`, and many doorbell/interrupt/register macros per hardware generation.
- Dependencies: Linux PCI/SCSI/interrupt types, DMA address model, and the rest of the arcmsr implementation. Externs tie this header to sysfs and IOP message-buffer helpers.
- Integration role: de facto ABI surface between host driver, firmware, and MMIO hardware. `AdapterControlBlock` centralizes runtime state: queue indices, locks, firmware properties, coherent-memory pointers, message buffers, timers, and per-adapter register mappings.
- Risks: very large mixed-purpose header with legacy style, many packed/wire structs and chip-generation-specific constants; comments indicate multiple incompatible hardware families sharing one codebase, raising maintenance cost and misprogramming risk.
- Study notes: read `AdapterControlBlock` first, then map relevant message-unit struct for each adapter type. The command path revolves around `CommandControlBlock` embedding `ARCMSR_CDB`.

## `sources/bpf-next/drivers/scsi/arcmsr/arcmsr_attr.c`
- Purpose: exports Areca driver state and firmware mailbox access through sysfs, including binary message channels and read-only host attributes.
- Important symbols: binary sysfs handlers `arcmsr_sysfs_iop_message_read/write/clear`, setup/teardown helpers `arcmsr_alloc_sysfs_attr()` / `arcmsr_free_sysfs_attr()`, and the `host_*` device attributes for driver/firmware metadata and counters.
- Dependencies: `AdapterControlBlock` ring-buffer fields and flags from `arcmsr.h`, helper functions implemented elsewhere (`arcmsr_write_ioctldata2iop`, `arcmsr_Read_iop_rqbuffer_data`, `arcmsr_clear_iop2drv_rqueue_buffer`, `arcmsr_get_iop_rqbuffer`), sysfs binary-file API, circular-buffer macros, and capability checks.
- Integration role: user/admin control surface. It bridges firmware message queues into userspace-visible `mu_read`, `mu_write`, and `mu_clear`, and exposes host state like firmware model/version and reset/abort counters.
- Risks: binary message transport is stateful and lock-sensitive; write path returns `0` to mean “retry” when the firmware queue is busy; only `CAP_SYS_ADMIN` gates raw message access; queue overflow recovery relies on flag-driven retry logic.
- Study notes: the read/write handlers manipulate software shadow ring buffers, not MMIO directly, except when nudging helper routines to synchronize with firmware. The attribute group exported through `arcmsr_host_groups` is the stable discovery surface for general monitoring.
