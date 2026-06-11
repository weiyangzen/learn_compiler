## `sources/bpf-next/drivers/memstick/core/ms_block.c`
- Purpose: legacy Sony MemoryStick block driver; implements card init, boot-block parsing, bad-block handling, an FTL (`lba_to_pba_table`, zone/free-block tracking), a page/block write cache, and blk-mq request servicing on top of `memstick_dev`.
- Key symbols/deps/integration: scatterlist helpers (`msb_sg_copy`, `msb_sg_compare_to_buffer`), protocol state machines (`h_msb_read_page`, `h_msb_write_block`, `h_msb_send_command`, reset/parallel switch), media management (`msb_read_boot_blocks`, `msb_ftl_scan`, `msb_update_block`), and queued I/O (`msb_io_work`, `msb_queue_rq`); depends heavily on memstick core register/TPC APIs, blk-mq, timers, workqueues, bitmaps, and IDR.
- Risks/study notes: many paths assume single-threaded I/O state mutation; cache validity is held in a single `unsigned long` bitmap, so page-count assumptions matter; resume path contains suspicious buffer/table checks (`sg_init_table(msb->prealloc_sg, ...)` on the old object and `memcmp(..., logical_block_count)` without `sizeof(u16)`), worth reviewing first if suspend/resume correctness matters.

## `sources/bpf-next/drivers/memstick/core/ms_block.h`
- Purpose: private header for the legacy block driver; defines on-media boot structures, driver constants, runtime state (`struct msb_data`), state-machine enums, and debug helpers.
- Key symbols/deps/integration: media geometry/FTL constants (`MS_BLOCKS_IN_ZONE`, `MS_BLOCK_INVALID`, boot IDs), packed wire-layout structs (`ms_boot_header`, `ms_boot_page`, `ms_cis_idi`), and the large per-device state object that ties block layer, cache, FTL, memstick registers, and protocol state together; depends on `linux/memstick.h` for register/bit definitions.
- Risks/study notes: all packed structs are ABI/on-media sensitive and paired with manual endian conversion in `.c`; `valid_cache_bitmap` is a single-word bitmap, so the implementation is not a generic arbitrary-page-count cache; this file is the quickest map of what persistent media metadata the driver trusts.

## `sources/bpf-next/drivers/memstick/core/mspro_block.c`
- Purpose: MemoryStick Pro block driver; much thinner than `ms_block.c` because it relies on card-exposed attributes instead of building a legacy FTL in software.
- Key symbols/deps/integration: sysfs attribute parsing/display (`mspro_sys_attr`, `mspro_block_read_attributes`, `mspro_block_attr_show_*`), request protocol handlers (`h_mspro_block_transfer_data`, `h_mspro_block_wait_for_ced`), interface negotiation (`mspro_block_switch_interface`), and blk-mq disk setup (`mspro_block_init_disk`); integrates memstick core, sysfs, blk-mq, and host capabilities (`MEMSTICK_CAP_PAR4/PAR8`).
- Risks/study notes: request flow is still single-outstanding-request and callback-driven; attribute decoding mixes raw copies with selective endian conversion, so new attribute consumers must be careful; good comparison point against `ms_block.c` to separate “legacy flash management” from “host/card transport”.

## `sources/bpf-next/drivers/memstick/host/Kconfig`
- Purpose: Kconfig menu for MemoryStick host controller drivers.
- Key symbols/deps/integration: exposes `MEMSTICK_TIFM_MS`, `MEMSTICK_JMICRON_38X`, `MEMSTICK_R592`, and `MEMSTICK_REALTEK_USB`; each depends on the underlying bus/subsystem (`PCI` or `MISC_RTSX_USB`) and names the resulting module.
- Risks/study notes: no hidden logic here beyond dependency wiring; this is the build-time entry point for which host backends can service the core memstick block drivers.

## `sources/bpf-next/drivers/memstick/host/Makefile`
- Purpose: maps host-driver config symbols to object files.
- Key symbols/deps/integration: `obj-$(CONFIG_MEMSTICK_TIFM_MS) += tifm_ms.o`, `...JMICRON... += jmb38x_ms.o`, `...R592... += r592.o`, `...REALTEK_USB... += rtsx_usb_ms.o`; this is the linkage layer from Kconfig to compiled host backends.
- Risks/study notes: straightforward, but useful for spotting the exact object names when tracing module load paths or symbol ownership.

## `sources/bpf-next/drivers/memstick/host/jmb38x_ms.c`
- Purpose: PCI host driver for JMicron JMB38x MemoryStick readers; translates memstick requests into controller MMIO commands with IRQ-driven completion.
- Key symbols/deps/integration: controller register map/constants, per-slot host state (`struct jmb38x_ms_host`), FIFO/PIO and DMA helpers, command engine (`jmb38x_ms_issue_cmd`, `jmb38x_ms_complete_cmd`), ISR/tasklet submission, interface switching, and PCI probe/remove/PM paths; integrates as a `memstick_host` provider with PAR4/PAR8 capability bits.
- Risks/study notes: DMA path assumes exactly one mapped SG entry; raw `unsigned int *` accesses and manual FIFO packing make alignment/endian assumptions explicit; interrupt/tasklet/timer interaction is performance-oriented but makes teardown/error cases the main areas to audit.

## `sources/bpf-next/drivers/memstick/host/r592.c`
- Purpose: PCI host driver for Ricoh R5C592 readers; implements memstick transport using either DMA or PIO plus a dedicated kernel thread for request execution.
- Key symbols/deps/integration: register helpers (`r592_read_reg*`/`write_reg*`), mode/power control, FIFO DMA and PIO transfer helpers, TPC executor (`r592_execute_tpc`), request thread (`r592_process_thread`), IRQ/detect timer logic, and PCI lifecycle hooks; depends on `r592.h`, memstick core, kthread, kfifo, DMA, and PCI.
- Risks/study notes: code itself documents hidden DMA assumptions (single SG, exact 512-byte FIFO use); PIO spill-buffer logic is subtle and easy to regress; unlike the tasklet-based hosts, forward progress depends on the request thread and controller polling/reset behavior.

## `sources/bpf-next/drivers/memstick/host/r592.h`
- Purpose: hardware definition header for the Ricoh driver; provides register offsets, bitfields, `struct r592_device`, and debug macros.
- Key symbols/deps/integration: TPC/FIFO/IRQ/DMA register definitions, device state fields for MMIO, thread, DMA scratch page, and spill FIFO; used directly by `r592.c` to keep protocol code readable.
- Risks/study notes: the include guard is incomplete in the visible file (`#ifndef R592_H` without a matching `#define R592_H`), which is a real multiple-inclusion hazard; many constants encode undocumented hardware behavior, so this header is the reference sheet for any low-level audit.

## `sources/bpf-next/drivers/memstick/host/rtsx_usb_ms.c`
- Purpose: platform-side Realtek USB MemoryStick host driver layered on the `rtsx_usb` core; sends controller register scripts plus bulk transfers instead of MMIO.
- Key symbols/deps/integration: `struct rtsx_usb_ms`, pull-control and power sequencing helpers, byte-vs-bulk transfer routines (`ms_write_bytes`, `ms_read_bytes`, `ms_transfer_data`), workqueue-based request execution, card polling, and system/runtime PM callbacks; integrates as a `memstick_host` backed by `rtsx_ucr`.
- Risks/study notes: card change detection is partly polling-based after power-on; error recovery depends on controller-specific register clears (`ms_clear_error`); transport mode varies by card type and interface mode, so this file is the main place to study USB-specific deviations from PCI hosts.

## `sources/bpf-next/drivers/memstick/host/tifm_ms.c`
- Purpose: TI FlashMedia host driver; services memstick requests through TI socket registers with either DMA or FIFO PIO.
- Key symbols/deps/integration: socket status/system bit definitions, per-host state (`struct tifm_ms`), FIFO read/write helpers, command issue/complete path, interrupt handlers (`tifm_ms_data_event`, `tifm_ms_card_event`), tasklet submission, and simple power/interface parameter handling; integrates through the `tifm` socket abstraction and exports PAR4 when supported.
- Risks/study notes: DMA is only used for long-data power-of-two sizes; timeout handling ejects the card, so failures are escalated aggressively; `mode_mask` is the key knob for serial vs parallel signaling behavior.

## `sources/bpf-next/drivers/message/Makefile`
- Purpose: top-level build file for the `drivers/message` subtree.
- Key symbols/deps/integration: only visible rule is `obj-$(CONFIG_FUSION) += fusion/`, so this file just gates the Fusion MPT subdirectory on one Kconfig symbol.
- Risks/study notes: no runtime logic; useful only as the build entry point into the Fusion sources included in this manifest.

## `sources/bpf-next/drivers/message/fusion/Kconfig`
- Purpose: Kconfig surface for Fusion MPT drivers.
- Key symbols/deps/integration: transport drivers `FUSION_SPI`, `FUSION_FC`, `FUSION_SAS`; support modules `FUSION_CTL`, `FUSION_LAN`; tuning/debug switches `FUSION_MAX_SGE` and `FUSION_LOGGING`; dependencies tie these to PCI, SCSI, FC/SAS attrs, and NET_FC.
- Risks/study notes: `FUSION_MAX_SGE` is the main behavior/perf knob exposed here; the file is configuration-only but tells you which functional slices exist and which objects should appear in the Fusion build.

## `sources/bpf-next/drivers/message/fusion/Makefile`
- Purpose: object composition for Fusion MPT drivers.
- Key symbols/deps/integration: SPI/FC/SAS each share `mptbase.o` and `mptscsih.o` with a transport-specific object; `mptctl.o` and `mptlan.o` are optional extras; commented `ccflags-y` notes how verbose logging is enabled when `CONFIG_FUSION_LOGGING` is set.
- Risks/study notes: this file is the shortest map of which modules share common core code versus transport-specific frontends.

## `sources/bpf-next/drivers/message/fusion/lsi/mpi.h`
- Purpose: protocol/ABI header for LSI Fusion Message Passing Interface (MPI); defines controller register offsets, message headers, function codes, SGE layouts, status codes, and version constants.
- Key symbols/deps/integration: version macros (`MPI_VERSION_*`, `MPI_HEADER_VERSION_*`), IOC state/fault codes, doorbell/register offsets, request/reply header structs, function IDs, SGE structs/macros, and `MPI_IOCSTATUS_*` result codes; this is shared-definition infrastructure for Fusion driver code rather than an implementation unit.
- Risks/study notes: ABI sensitivity is very high here because layout and bit encodings are contract data; visible typedefs rely on external base types (`U8`, `U16`, `U32`, `U64`, `MPI_POINTER`) not defined in this file; if researching Fusion behavior, start here for the wire vocabulary, then map usages in the driver sources.
