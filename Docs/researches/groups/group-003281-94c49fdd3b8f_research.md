## `sources/bpf-next/drivers/scsi/stex.c`
Purpose: PCI SCSI low-level driver for Promise SuperTrak EX controllers, spanning several hardware families (`st_shasta`, `st_yosemite`, `st_yel`, `st_P3`) with distinct MMIO protocols, queue formats, and reset/handshake flows.

Important symbols/configuration: `struct st_hba` is the live adapter state; `struct st_ccb` tracks in-flight commands; `stex_card_info[]` binds hardware type to queue sizing and function pointers; `msi` module parameter toggles MSI except where forced for `st_P3`; `driver_template` wires SCSI midlayer hooks; `stex_pci_tbl[]` defines supported PCI IDs.

Dependencies/integration: tightly coupled to Linux PCI, DMA, workqueue, reboot notifier, and SCSI midlayer APIs. Integration is via `stex_probe()` allocating coherent DMA rings plus status/scratch/copy areas, then handshake, `scsi_add_host()`, and `scsi_scan_host()`. Interrupt handling splits between legacy MU (`stex_intr()`/`stex_mu_intr()`) and SS-style devices (`stex_ss_intr()`/`stex_ss_mu_intr()`).

Protocol/data-path notes: requests are built in `stex_queuecommand_lck()`, optionally short-circuiting several commands (`MODE_SENSE_10`, `INQUIRY`, `PASSTHRU_GET_DRVVER`). SG mapping differs between classic and SS controllers (`stex_map_sg()` vs `stex_ss_map_sg()`). Completion translates firmware SRB/SCSI status to Linux result codes in `stex_scsi_done()`.

Risks: heavy reliance on controller-specific magic offsets and doorbell semantics; lots of shared mutable queue indices under host lock; abort/reset paths can race with interrupts and workqueue-driven resets; hardcoded special-case command emulation means behavioral quirks are firmware-family-specific. `register_reboot_notifier()` is called in probe and unregistered in several teardown paths, so lifetime review matters.

Study notes: follow `stex_probe()` -> `stex_handshake()` -> `stex_queuecommand_lck()` -> `stex_*_send_cmd()` -> interrupt completion path. The reset story is central: `stex_do_reset()` dispatches to hardware-family-specific resets, flushes outstanding requests with `return_abnormal_state()`, then re-handshakes.

## `sources/bpf-next/drivers/scsi/storvsc_drv.c`
Purpose: Hyper-V synthetic storage miniport that translates Linux SCSI commands into Hyper-V VMBus `vstor_packet` protocol messages for SCSI, IDE, and Fibre Channel virtual devices.

Important symbols/configuration: wire protocol is defined inline by `enum vstor_packet_operation`, `struct vmscsi_request`, and `struct vstor_packet`. Global tunables include `storvsc_ringbuffer_size`, `storvsc_max_hw_queues`, `storvsc_vcpus_per_sub_channel`, `ring_avail_percent_lowater`, and `logging_level`. `vmstor_proto_version` is negotiated at runtime.

Dependencies/integration: depends on Hyper-V core/VMBus APIs, SCSI midlayer, blk-mq tags, FC transport when enabled, and workqueues for scan/remove handling. `storvsc_probe()` allocates a SCSI host plus `struct storvsc_device`, opens the VMBus channel, negotiates protocol/properties, optionally creates subchannels, then registers/scans the SCSI host.

Data-path notes: `storvsc_queuecommand()` builds a `struct storvsc_cmd_request`, maps scatter-gather into Hyper-V PFN arrays, and sends via `storvsc_do_io()`. Request IDs are derived from blk-mq tags with `storvsc_next_request_id()`. Completion is driven from `storvsc_on_channel_callback()`, which validates packet size/ID, locates the original command by tag, unmaps DMA, and routes to `storvsc_on_receive()` / `storvsc_command_completion()`.

Concurrency/multiqueue: multichannel support is negotiated and implemented via per-CPU/subchannel mapping in `stor_chns[]`, `alloced_cpus`, `get_og_chn()`, and `storvsc_change_target_cpu()`. Queue selection tries current CPU, same NUMA node, then any allocated CPU.

Risks: unsolicited packet handling is subtle; correctness depends on request ID discipline and packet size validation. Suspend/remove require strict draining via `num_outstanding_req` and `destroy` gating. Error handling intentionally rescans/removes LUNs on specific SRB/sense combinations, so upper-layer effects are policy-heavy.

Study notes: read in this order: protocol structs/macros, `storvsc_channel_init()`, `storvsc_queuecommand()`, `storvsc_do_io()`, `storvsc_on_channel_callback()`, then hotplug/error helpers. The code is both transport and policy layer, not just a thin HBA shim.

## `sources/bpf-next/drivers/scsi/sun3_scsi.c`
Purpose: Sun3 NCR5380 frontend with Sun3-specific DMA plumbing, supporting both onboard and VME variants through conditional compilation around the same source body.

Important symbols/configuration: NCR5380 generic core is customized by preprocessor hooks (`NCR5380_read/write`, queue/reset/abort callbacks, DMA hooks) before including `NCR5380.h` and `NCR5380.c`. Module params `setup_can_queue`, `setup_cmd_per_lun`, `setup_sg_tablesize`, and `setup_hostid` override `sun3_scsi_template`.

Dependencies/integration: depends on m68k Sun3 I/O/DVMA APIs, platform resources, and the generic NCR5380 core. The platform probe maps controller registers, optionally allocates DVMA UDC state, initializes `NCR5380_hostdata`, requests IRQ, then registers/scans the host.

DMA notes: `sun3scsi_dma_setup()` maps buffers into DVMA/VME space and programs either VME DMA registers or the onboard UDC plus FIFO. `sun3scsi_dma_xfer_len()` suppresses DMA for short transfers or passthrough requests. `sun3scsi_dma_finish()` reconstructs residual data, including odd trailing bytes left in hardware FIFOs.

Risks: several DMA globals (`dregs`, `udc_regs`, `sun3_dma_orig_addr`, `last_residual`) are file-static rather than per-host, which matches the comment that multiple VME boards are not yet supported. Error handling is old-style and hardware-specific; FIFO drain and residual-byte fixups are fragile.

Study notes: the key architectural trick is source-level specialization of the NCR5380 core through macros. To understand behavior, read the macro block first, then DMA helpers, then probe/remove.

## `sources/bpf-next/drivers/scsi/sun3_scsi_vme.c`
Purpose: thin variant wrapper that builds the VME flavor of the Sun3 NCR5380 driver by defining `SUN3_SCSI_VME` and reusing `sun3_scsi.c`.

Important symbols/configuration: no logic of its own beyond `#define SUN3_SCSI_VME`; all behavior is selected by `#ifdef SUN3_SCSI_VME` branches in the included source.

Dependencies/integration: compilation-time inclusion means this file shares all runtime integration and risks of `sun3_scsi.c`, but selects VME register mapping, VME DVMA setup, different platform naming, and VME-specific probe heuristics.

Risks: because this is include-based code generation, changes in `sun3_scsi.c` affect both modules; symbol/static-state sharing assumptions must remain valid for separate translation units.

Study notes: treat this as a build-time configuration selector, not an independent driver implementation.

## `sources/bpf-next/drivers/scsi/sun3x_esp.c`
Purpose: ESP SCSI frontend for Sun3x systems, adapting the generic `esp_scsi` core to Sun3x DMA and MMIO register layout.

Important symbols/configuration: `sun3x_esp_ops` provides hardware callbacks required by the ESP core (`esp_write8`, `irq_pending`, `reset_dma`, `dma_drain`, `send_dma_cmd`, etc.). The file works around m68k endian/MMIO assumptions with custom `dma_read32`/`dma_write32` macros using raw volatile access.

Dependencies/integration: depends on Sun3x DMA register definitions from `<asm/dma.h>`, DVMA/coherent DMA allocation, platform resources, and `esp_scsi.h` generic infrastructure. `esp_sun3x_probe()` allocates `struct esp`, maps ESP and DMA registers, allocates a coherent command block, requests IRQ, sets chip parameters, then calls `scsi_esp_register()`.

DMA/IRQ notes: DMA setup is relatively simple compared to SBUS ESP. `sun3x_esp_send_dma_cmd()` programs transfer counts, enables DMA direction in CSR, writes DMA address, then dispatches the ESP command. Interrupt pending/error status is derived from DMA CSR bits.

Risks: the raw 32-bit register access workaround is architecture-sensitive and explicitly marked as a temporary hack. Remove path disables DMA interrupts but does not iounmap registers in the visible code, implying cleanup may be delegated inside `scsi_esp_unregister()` or may merit audit.

Study notes: compare this file against `sun_esp.c` to see the minimal board-specific contract expected by `esp_scsi`.

## `sources/bpf-next/drivers/scsi/sun_esp.c`
Purpose: SBUS/Sparc frontend for NCR/Emulex ESP-family controllers, including classic `espdma` and HME/FAS variants.

Important symbols/configuration: `enum dvma_rev` classifies DMA engines; `sbus_esp_ops` exports the hardware operations expected by `esp_scsi`; helpers like `esp_get_scsi_id()`, `esp_get_differential()`, `esp_get_clock_params()`, and `esp_get_bursts()` derive runtime configuration from OF properties.

Dependencies/integration: depends on Open Firmware device tree, SBUS DMA APIs, platform devices, and `esp_scsi` core. Probe discovers the associated DMA device node, maps DMA and ESP registers, allocates the command block, requests IRQ, populates host properties, and registers with `scsi_esp_register()`.

Hardware adaptation notes: `sbus_esp_reset_dma()` and `sbus_esp_send_dma_cmd()` contain the main chip-family differences, especially for `dvmahme` and rev-specific burst/FIFO handling. DMA burst sizing and SBUS64 capability are negotiated from OF properties and platform capability helpers.

Risks: device behavior is highly revision-specific, with many branches on `dmarev` and `esp->rev`; mistakes in those conditionals can silently break DMA timing. OF parent/child relationships are assumed when locating the DMA companion device. Remove path must unmap both ESP and DMA register sets and release the reference obtained with `of_find_device_by_node()`.

Study notes: the useful reading sequence is probe path, property extraction helpers, then `sbus_esp_ops`. This file is mostly platform glue around the generic ESP engine.

## `sources/bpf-next/drivers/scsi/sym53c8xx_2/Makefile`
Purpose: builds the modularized SYM53C8XX driver from firmware, glue, transport, allocator, and NVRAM pieces.

Important symbols/configuration: `sym53c8xx-objs := sym_fw.o sym_glue.o sym_hipd.o sym_malloc.o sym_nvram.o` declares the final composite object; `obj-$(CONFIG_SCSI_SYM53C8XX_2)` gates module inclusion on Kconfig.

Dependencies/integration: this Makefile makes `sym_fw.o` only one part of the complete driver; the visible headers and firmware source are not standalone.

Risks: object ordering matters when generated script data and glue symbols must resolve consistently, though nothing unusual is visible here.

Study notes: use this file to anchor which translation units participate in the driver and what visible subset is missing from the prompt.

## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym53c8xx.h`
Purpose: driver-wide configuration header for the SYM53C8XX PCI SCSI driver, translating Kconfig options into compile-time policy and defining the user-tunable setup block.

Important symbols/configuration: `SYM_CONF_DMA_ADDRESSING_MODE`, `SYM_CONF_NVRAM_SUPPORT`, `SYM_CONF_MAX_TAG`, `SYM_CONF_MAX_TAG_ORDER`, `SYM_CONF_MAX_SG`, and `struct sym_driver_setup`. `SYM_LINUX_DRIVER_SETUP` seeds boot defaults; macros like `SYM_SETUP_MAX_TAG` alias fields of the global `sym_driver_setup`.

Dependencies/integration: depends on Kconfig symbols such as `CONFIG_SCSI_SYM53C8XX_DMA_ADDRESSING_MODE`, `CONFIG_SCSI_SYM53C8XX_MAX_TAGS`, and `CONFIG_SCSI_SYM53C8XX_DEFAULT_TAGS`. Other driver files consume these macros to size queues, enable features, and expose proc/user-debug support.

Risks: many behaviors are compile-time-fixed, including SG cap and DMA addressing mode. Some support macros are always enabled in-source rather than Kconfig-driven, which broadens API/debug surface. The setup struct includes `excludes[8]`, hinting device blacklisting logic elsewhere.

Study notes: read this before `sym_fw*` because many script structure sizes and conditionals depend on these constants.

## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_defs.h`
Purpose: low-level hardware and script-definition header for SYM53C8XX-family chips. It defines chip feature bits, MMIO register layout, and the embedded SCRIPTS instruction DSL used by the firmware blobs.

Important symbols/configuration: `struct sym_chip` describes per-chip capabilities via `FE_*` feature flags; `struct sym_reg` models the controller register block; a large macro set (`SCR_*`, `REG()`, `MASK()`, `IFTRUE()`, `WHEN()`, etc.) encodes SCRIPTS opcodes, relocations, phases, messages, and statuses.

Dependencies/integration: consumed by firmware headers/sources (`sym_fw.h`, `sym_fw.c`, `sym_fw1.h`) and likely core driver code not shown. The macros bridge C structs and the script processor’s instruction format, making this effectively an ABI definition between host code and on-chip microcode.

Risks: correctness depends on exact register offsets, bit encodings, and endianness assumptions. The SCRIPTS DSL is macro-heavy and opaque; small changes can silently alter firmware encoding. Many conditionals reference optional target-role support not shown here.

Study notes: this is the key glossary for the SYM driver. Understand `struct sym_reg`, relocation markers, and `SCR_*` instruction forms before reading firmware generation code.

## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_fw.c`
Purpose: firmware selection, setup, patching, and relocation logic for the SYM53C8XX driver’s on-chip/main-memory SCRIPTS programs.

Important symbols/configuration: includes firmware templates from `sym_fw1.h` and `sym_fw2.h`, materializes offset tables (`sym_fw1a_ofs`, `sym_fw2b_ofs`, etc.), and defines per-firmware setup/patch hooks (`sym_fw1_setup/patch`, `sym_fw2_setup/patch`). Public entry points in the visible file are `sym_find_firmware()` and `sym_fw_bind_script()`.

Dependencies/integration: depends on `sym_glue.h` plus types/macros from `sym_fw.h` and `sym_defs.h`; patch logic reaches into `struct sym_hcb`, PCI device ID/revision, and feature bits. Integration flow is: choose firmware based on chip features, fill variable SG move tables, compute script bus addresses, patch hardware/runtime-specific instructions, then relocate all script references.

Relocation notes: `sym_fw_bind_script()` walks raw script dwords, scriptifies opcodes with `cpu_to_scr()`, recognizes address-bearing instructions, and rewrites tagged relocations (`RELOC_REGISTER`, `RELOC_LABEL_A/B`, `RELOC_SOFTC`) into runtime bus/MMIO addresses. `SCR_DATA_ZERO` marks reserved data slots rather than executable instructions.

Risks: relocation/parser logic is inherently brittle; unrecognized opcodes or wrong length bookkeeping cause runtime failure or `panic()`. Patch routines conditionally nop out instructions based on chip features and specific PCI revisions, so firmware behavior is hardware-stepping-sensitive.

Study notes: read `sym_fw.h` and `sym_defs.h` first. Then follow `sym_find_firmware()` -> `sym_fw*_setup()` -> `sym_fw*_patch()` -> `sym_fw_bind_script()`.

## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_fw.h`
Purpose: shared interface for SYM firmware templates, offsets, runtime bus-address tables, relocation tags, and firmware descriptors.

Important symbols/configuration: macro families `SYM_GEN_FW_A/B/Z` enumerate exported labels within script sections; `struct sym_fwa_ofs`, `sym_fwb_ofs`, `sym_fwz_ofs` store section-relative offsets; `struct sym_fwa_ba`, `sym_fwb_ba`, `sym_fwz_ba` store runtime bus addresses; `struct sym_fw` is the top-level firmware descriptor; `SYM_FW_ENTRY()` constructs one.

Dependencies/integration: this header connects script template headers (`sym_fw1.h`, `sym_fw2.h`) with relocation/setup code in `sym_fw.c`. It also exposes relocation constants (`RELOC_SOFTC`, `RELOC_LABEL_A`, etc.) and address-generation macros (`HADDR_*`, `RADDR_*`, `SYM_GEN_PADDR_*`) used inside script definitions.

Risks: the interface relies on exact structural alignment between script C structs and emitted instruction arrays. If a script template changes but offset-generation macros or length fields are not updated, relocation and label exports break.

Study notes: this file defines the metamodel of SYM firmware. It is the shortest path to understanding how C code names script labels and how script source refers back into host data structures.

## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_fw1.h`
Purpose: first-generation SYM SCRIPTS firmware template, expressed as C structs plus initialized opcode arrays for script sections A, B, and Z.

Important symbols/configuration: `struct SYM_FWA_SCR`, `SYM_FWB_SCR`, and `SYM_FWZ_SCR` define fixed layout and label offsets for the executable/data regions. Many section lengths are conditional on `SYM_CONF_*` and optional target-role/IARB support. Script labels such as `start`, `dispatch`, `reselected`, `data_in`, `msg_in_etc`, and `data_ovrun` are the named entry points later exported via offsets.

Dependencies/integration: consumes the SCRIPTS DSL from `sym_defs.h` and relocation helpers from `sym_fw.h`. `sym_fw.c` includes this header multiple times under macro rebinding to derive offset tables and firmware descriptors, then fills the variable SG-transfer regions at runtime.

Behavior notes: script A handles scheduling, selection, phase dispatch, disconnect/reselect, and PM mini-scripts; script B handles negotiation, message processing, abort paths, overruns, and auxiliary data slots; script Z provides a small initialization/snoop test program. Numerous comments document intended controller behavior and coordination with C-side interrupt/error handling.

Risks: this is effectively handwritten microcode in C initializers. Structural lengths must stay synchronized with content; the header explicitly warns that edits require length updates. Self-modifying script areas (`_sms_*`) and data placeholders (`SCR_DATA_ZERO`) make maintenance error-prone.

Study notes: treat this as firmware source, not ordinary C logic. Start with the section-struct declarations to understand label boundaries, then read the initialized arrays as a state machine: scheduler/select path, phase dispatch, completion/disconnect, reselection, then helper/message scripts.
