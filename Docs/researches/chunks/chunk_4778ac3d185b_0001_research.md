# Chunk Research: chunk_4778ac3d185b_0001

Source path: `sources/linux/drivers/scsi/advansys.c`
Line range: 1-8606

## Scope

This chunk covers the beginning and most of the operational core of the Linux AdvanSys SCSI host adapter driver. It includes the file headers, kernel/SCSI includes, constants, narrow-board and wide-board hardware structure definitions, debug/proc reporting helpers, firmware loading, chip initialization for narrow ASC1000 and wide ASC3550/38C0800/38C1600 families, interrupt handling, reset handling, per-device configuration, request construction, and queue submission.

The range ends in the middle of `AscInitAscDvcVar()` immediately after `asc_dvc->bug_fix_cntl = 0;`, so the narrow-board device-variable initialization path is incomplete in this chunk.

## APIs And Data Defined

- Driver identity and feature macros: `DRV_NAME`, `ASC_VERSION`, `ADVANSYS_STATS`, PCI vendor/device IDs, bus-type flags, queue/status/control bit masks, SCSI negotiation constants, EEPROM fields, firmware microcode memory offsets, register offsets, and narrow/wide chip capability flags.
- Low-level I/O API macros for narrow adapters use port I/O wrappers: `inp()`, `outp()`, `inpw()`, `outpw()`, `AscGetChip*()`, `AscSetChip*()`, `AscReadLram*()`, and `AscWriteLram*()`.
- Wide-adapter I/O API macros use MMIO: `ADV_MEM_READB/W`, `ADV_MEM_WRITEB/W/DW`, `AdvReadByteRegister()`, `AdvWriteWordRegister()`, `AdvReadWordLram()`, `AdvWriteDWordLramNoSwap()`, and related register/LRAM access helpers.
- Narrow request and completion structures are defined: `ASC_SCSIQ_1` through `ASC_SCSIQ_4`, `ASC_QDONE_INFO`, `ASC_SG_LIST`, `ASC_SG_HEAD`, `ASC_SCSI_Q`, BIOS request forms, and RISC queue forms. These structures mirror the ASC1000 microcode queue layout and rely on fixed offsets such as `ASC_SCSIQ_B_STATUS`, `ASC_SCSIQ_D_DATA_ADDR`, and `ASC_SCSIQ_CDB_BEG`.
- Narrow adapter state structures include `ASC_DVC_CFG`, `ASC_DVC_VAR`, `ASC_DVC_INQ_INFO`, `ASC_CAP_INFO`, `ASCEEP_CONFIG`, and the overrun-buffer fields used for DMA.
- Wide EEPROM and adapter structures include `ADVEEP_3550_CONFIG`, `ADVEEP_38C0800_CONFIG`, `ADVEEP_38C1600_CONFIG`, `ADV_CARR_T`, `ADV_DVC_CFG`, `ADV_SG_BLOCK`, `ADV_SCSI_REQ_Q`, `adv_sgblk_t`, `adv_req_t`, and `ADV_DVC_VAR`. Multi-byte fields consumed by firmware are explicitly little-endian.
- Driver-private state is centralized in `struct asc_board`, which combines Linux `Scsi_Host` linkage, board flags, narrow/wide device variables, EEPROM snapshots, statistics, narrow SDTR data, wide MMIO/remap state, request DMA memory, SG DMA pool, and BIOS metadata.
- Linux SCSI entry points visible here include `advansys_info()`, `advansys_sdev_configure()`, `advansys_queuecommand_lck()`, `DEF_SCSI_QCMD(advansys_queuecommand)`, `advansys_reset()`, `advansys_biosparam()`, and `advansys_interrupt()`.
- Debug and reporting helpers print driver, EEPROM, board, BIOS, device, stats, and request structures, gated by `ADVANSYS_DEBUG`, `ADVANSYS_STATS`, and `CONFIG_PROC_FS`.

## Control Flow

Initialization flow visible in this chunk:

1. Narrow ASC1000 setup uses `AscInitAsc1000Driver()`: optionally reset SCSI bus, validate chip signature, disable interrupts, initialize LRAM queue links, load `advansys/mcode.bin` via `request_firmware()`, verify checksum, write microcode metadata, map the overrun buffer for DMA, set the RISC PC, start the chip, and enable interrupts.
2. Wide setup uses chip-family-specific initializers: `AdvInitAsc3550Driver()`, `AdvInitAsc38C0800Driver()`, and `AdvInitAsc38C1600Driver()`. Each validates `chip_type`, saves BIOS/RISC variables, loads a family firmware blob, verifies/decompresses it through `AdvLoadMicrocode()`, restores BIOS memory, writes microcode defaults, programs SCSI configuration/termination, initializes carrier queues, starts RISC execution, and optionally resets the SCSI bus.
3. The ASC38C1600 path adds local RAM BIST pre-test and RAM test before firmware loading, enables PPR/AIPP where applicable, uses the COMMA register for carrier notification, and applies the documented 16 KiB memory workaround.

I/O submission flow:

1. `advansys_queuecommand_lck()` records stats and calls `asc_execute_scsi_cmnd()`.
2. `asc_execute_scsi_cmnd()` chooses narrow or wide behavior through `ASC_NARROW_BOARD(boardp)`.
3. Narrow commands are built by `asc_build_req()`, which maps the sense buffer, maps the data SG list, allocates a flexible `ASC_SG_HEAD` when needed, fills CDB/target/tag fields, and returns `ASC_NOERROR`, `ASC_BUSY`, or `ASC_ERROR`.
4. Narrow commands are submitted by `AscExeScsiQueue()`, which computes required microcode queue slots, handles SDTR message-out setup, applies old-chip bug workarounds, checks per-target and total queue limits, writes SG and command queues into LRAM, advances the free queue head, and updates queue counters.
5. Wide commands are built by `adv_build_req()`, which indexes the preallocated `adv_req_t` array by block tag, stores `scp` in `host_scribble`, maps sense/data DMA, creates chained `ADV_SG_BLOCK`s from `adv_sgblk_pool`, and fills `ADV_SCSI_REQ_Q`.
6. Wide commands are submitted by `AdvExeScsiQueue()`, which allocates a carrier, links the request onto the initiator command queue, updates pending-carrier count, and notifies firmware by tickle register or COMMA register depending on chip type.

Completion and interrupt flow:

1. `advansys_interrupt()` locks `shost->host_lock`, dispatches to `AscISR()` or `AdvISR()`, updates interrupt stats, and returns `IRQ_HANDLED` only when a relevant interrupt is observed.
2. `AscISR()` rejects uninitialized/reentrant states, acknowledges narrow interrupts, handles chip-halted negotiation events through `AscIsrChipHalted()`, drains done queues through `AscIsrQDone()`, restores LRAM/control state, and clears `is_in_int`.
3. `AscIsrQDone()` copies completion data out of LRAM, frees SG queue entries, updates per-device and global queue counters, handles queue-full throttling recovery, normalizes selected error cases, and calls `asc_isr_callback()` unless callback suppression is requested.
4. `asc_isr_callback()` resolves the SCSI command by tag, unmaps the narrow sense DMA buffer, translates firmware status into Linux SCSI result bytes, records residual underruns, marks initialized target IDs, and completes via `asc_scsi_done()`.
5. `AdvISR()` reads and clears wide interrupt status, dispatches asynchronous event callbacks for INTRB conditions, walks completed response carriers, recycles carriers to the freelist, normalizes good-status completions, and calls `adv_isr_callback()`.
6. `adv_isr_callback()` resolves the command from `srb_tag` and `host_scribble`, clears backreferences, unmaps sense DMA, translates status/result, records residual underruns, completes the command, and frees per-request wide SG blocks.

Reset and device-configuration flow:

- `advansys_reset()` reinitializes narrow firmware with `AscInitAsc1000Driver()` or wide firmware with `AdvResetChipAndSB()`, then polls `AdvISR()` for wide completions after reset.
- `AdvResetChipAndSB()` saves negotiated per-target variables, clears the BIOS signature to force a SCSI reset during reinitialization, resets the chip, reruns the proper wide initializer, restores BIOS signature and negotiation state, and returns boolean-style status.
- `advansys_sdev_configure()` delegates to narrow or wide configuration. Narrow configuration updates SDTR and tagged-queue bits in `ASC_DVC_VAR` and microcode LRAM. Wide configuration enables WDTR/SDTR/PPR/tag queuing in firmware variables based on EEPROM capability masks and `struct scsi_device` capability fields.
- `advansys_biosparam()` reports translated geometry based on narrow `ASC_CNTL_BIOS_GT_1GB` or wide `BIOS_CTRL_EXTENDED_XLAT`.

## State And Data Effects

- Hardware state is changed through port I/O and MMIO: chip control/status, SCSI configuration, RISC control, DMA configuration, interrupt enables, LRAM address/data windows, EEPROM command/data registers, tickle registers, and COMMA carrier notification.
- Firmware state is stored in adapter LRAM. The chunk writes microcode images, code checksums, microcode version/date fields, queue head/tail variables, negotiation bitmasks, per-target queue depths, default SCSI config, default memory config, BIOS memory regions, and idle command parameters.
- DMA state includes narrow overrun buffer mapping, per-command sense buffer mappings, SCSI data SG mappings through `scsi_dma_map()`, wide `adv_req_t` request DMA addresses, wide carrier DMA addresses, and SG block DMA-pool allocations.
- Queue state is split by adapter family. Narrow boards track LRAM queue numbers, `cur_total_qng`, `cur_dvc_qng[]`, `max_dvc_qng[]`, `last_q_shortage`, `queue_full_or_busy`, `unit_not_ready`, and `reqcnt[]`. Wide boards track carrier freelist, `icq_sp`, `irq_sp`, `carr_pending_cnt`, preallocated request slots, and linked SG blocks.
- Negotiation state includes narrow `init_sdtr`, `sdtr_done`, `sdtr_data[]`, `pci_fix_asyn_xfer`, and wide `wdtr_able`, `sdtr_able`, `ppr_able`, `tagqng_able`, plus firmware LRAM mirrors such as `ASC_MC_SDTR_DONE`, `ASC_MC_WDTR_DONE`, and `ASC_MC_PPR_ABLE`.
- Linux-visible command state is updated through `scp->result`, status/host byte setters, residual counts, `host_scribble`, `scsi_change_queue_depth()`, `scsi_dma_unmap()`, and `scsi_done()`.
- Statistics state is updated with `ASC_STATS()` and `ASC_STATS_ADD()` when `ADVANSYS_STATS` is enabled.

## Dependencies

- Linux kernel infrastructure: module support, firmware loader, PCI/ISA/EISA bus support, I/O port/MMIO accessors, DMA mapping and DMA pools, spinlocks, delays, procfs/seq_file reporting, block layer tags, and SCSI midlayer APIs.
- SCSI definitions and helpers: `struct scsi_cmnd`, `struct scsi_device`, `struct Scsi_Host`, `scsi_cmd_priv()`, `scsi_cmd_to_rq()`, `scsi_host_find_tag()`, `scsi_dma_map()`, `scsi_dma_unmap()`, `scsi_for_each_sg()`, `scsi_change_queue_depth()`, `DEF_SCSI_QCMD`, status-byte helpers, command opcodes, queue tag values, and SCSI status constants.
- Firmware files are runtime dependencies: `advansys/mcode.bin`, `advansys/3550.bin`, `advansys/38C0800.bin`, and `advansys/38C1600.bin`.
- Hardware/firmware contracts are implicit dependencies. Fixed struct layouts, queue offsets, LRAM addresses, carrier alignment, and little-endian fields must match the adapter microcode.
- Later code outside this chunk provides EEPROM parsing, final device-variable initialization, board probing/allocation, host template registration, release paths, and bus-specific probe/remove/module entry points.

## Risks And Invariants

- Many structures are firmware ABIs, not ordinary internal C structs. Reordering or resizing `ADV_SCSI_REQ_Q`, `ADV_CARR_T`, narrow queue structures, or SG blocks would break microcode DMA interpretation.
- Endianness handling is critical. Firmware fields are little-endian, while port I/O helpers and comments rely on architecture-specific byte swapping. Missing `cpu_to_le32()`/`le32_to_cpu()` around DMA addresses or counts would corrupt requests.
- DMA cleanup has several early-return paths. In this chunk, some `adv_build_req()` failure branches after sense mapping or SG mapping return busy/error without visibly unmapping the sense buffer; merged analysis should inspect later fixes or historical expectations before changing behavior.
- `AdvBuildCarrierFreelist()` computes `if (i == carr_num)` inside a loop bounded by `i < carr_num`, making the apparent final-entry sentinel branch unreachable. The freelist still starts at carrier 1 and `adv_get_next_carrier()` rejects invalid offsets, but this is a visible invariant/risk for carrier-chain correctness.
- `adv_get_carrier()` and `adv_get_reqp()` use `BUG_ON()` for offset bounds. Bad firmware/carrier data can panic the kernel instead of failing a command gracefully.
- `AdvSendIdleCmd()` calls `BUG()` on timeout. A hung adapter or broken microcode idle command path becomes a kernel panic path.
- `AscIsrQDone()` contains a comment that `false_overrun` is always false; the overrun normalization branch is effectively disabled.
- Narrow request SG handling allocates `ASC_SG_HEAD` with `GFP_ATOMIC` and frees it immediately after `AscExeScsiQueue()` because the actual SG entries are copied into adapter LRAM. This is only safe while firmware does not retain the host pointer.
- Wide request handling stores `adv_req_t *` in `scp->host_scribble`; completion must clear it before freeing SG blocks to avoid duplicate completion or stale-pointer reuse.
- The driver depends on block-layer tags being bounded by the preallocated wide request array and on narrow tags being offset by one because firmware reserves tag zero.
- Queue-depth and queue-full recovery logic mutates per-target max depths at interrupt time. Incorrect accounting can permanently throttle or overrun device queues.
- Several reset paths sleep or delay for long periods (`mdelay(scsi_reset_wait * 1000)`) and must remain in contexts where sleeping/delay semantics are acceptable.
- The chunk is cut inside `AscInitAscDvcVar()`. Any conclusion about completed narrow variable defaults, EEPROM-derived setup, or chip-version handling requires the next chunk.

## Unresolved Cross-Chunk References

- `AscInitAscDvcVar()` continues after line 8606. The remaining assignments, chip version handling, queue-depth initialization, DMA count setup, SDTR period table selection, and bug-fix flag setup are outside this chunk.
- EEPROM read/write and configuration import functions start after this chunk, including `AscWriteEEPCmdReg()`, `AscReadEEPWord()`, `AscGetEEPConfig()`, `AscInitFromEEP()`, `AscInitGetConfig()`, `AscInitSetConfig()`, and wide EEPROM import functions.
- Wide board allocation and host registration are outside this range: `AdvInitGetConfig()`, `advansys_wide_init_chip()`, `advansys_wide_free_mem()`, `advansys_board_found()`, bus probe/remove functions, module init/exit, and any `scsi_host_template` wiring.
- The source range does not include the final release path that should unmap the narrow overrun buffer and free wide DMA resources, so lifecycle balance can only be partially checked here.
- The requested chunk includes calls to helper functions whose definitions are later in the file; examples include EEPROM helpers, board probe/setup helpers, and final module-registration code.
- The file's complete behavior depends on the following chunk for probe-time decisions that set `boardp->flags`, `ASC_DVC_VAR.bus_type`, firmware config fields, DMA memory allocation, IRQ registration, and SCSI host parameters.
