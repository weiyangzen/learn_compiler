## `sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_osm.c`
- Purpose: Linux OS-specific glue for the aic7xxx core; bridges Linux SCSI midlayer, DMA, IRQs, bus reset/error recovery, transport negotiation, module params, and host registration to generic `ahc_*` core logic.
- Important symbols/config: `AIC7XXX_RESET_DELAY`, `aic7xxx_tag_info[]`, global knobs like `aic7xxx_no_reset`, `aic7xxx_extended`, `aic7xxx_pci_parity`, `aic7xxx_allow_memio`, `aic7xxx_seltime`, `aic7xxx_periodic_otag`, module param string `aic7xxx`, and `aic7xxx_driver_template`.
- Dependencies/integration: depends heavily on `aic7xxx_osm.h`, `aic7xxx_inline.h`, Linux SCSI SPI transport APIs, and core functions such as `ahc_reset_channel`, `ahc_fetch_transinfo`, `ahc_queue_scb`, `ahc_intr`, `ahc_init`; `ahc_linux_init()` attaches SPI transport and dispatches PCI/EISA init.
- Notable behavior: `ahc_linux_run_command()` builds HSCBs/SG lists and enforces one-untagged-command rules; `ahc_done()` translates core completion state into Linux completion semantics and adaptive tag-depth feedback; `aic7xxx_setup()` parses legacy boot/module option syntax including brace-delimited `tag_info`.
- Risks/study notes: recovery path is intricate and race-prone (`ahc_linux_queue_recovery_cmd`, queue freeze/unfreeze comments explicitly note races); several stubs/no-ops (`ahc_platform_abort_scbs`, `ahc_platform_flushwork`) mean some semantics likely live elsewhere or are incomplete here; queue-depth control and negotiation updates are central to performance/debugging.

## `sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_osm.h`
- Purpose: Linux-facing portability layer header defining DMA abstractions, platform data, locking, transaction wrappers, and Linux declarations required by the generic aic7xxx core.
- Important symbols/config: `bus_dma_*` typedefs/wrappers, `AHC_NSEG`, `AIC7XXX_DRIVER_VERSION`, `struct ahc_linux_device`, `struct scb_platform_data`, `struct ahc_platform_data`, debug gating via `CONFIG_AIC7XXX_DEBUG_ENABLE` and `CONFIG_AIC7XXX_REG_PRETTY_PRINT`.
- Dependencies/integration: includes Linux PCI/SCSI/transport headers plus local `cam.h`, `queue.h`, `scsi_message.h`, `aiclib.h`, then `aic7xxx.h`; exports PCI/EISA init hooks and transaction status helpers used throughout `aic7xxx_osm.c` and PCI code.
- Risks/study notes: DMA abstraction is intentionally thin and Linux-specific; `ahc_dmamap_sync` is a no-op macro with a comment questioning correctness on some architectures; several inline hooks are empty (`ahc_scb_timer_reset`, `ahc_platform_scb_free`, notification hook), so behavior must be validated in core paths rather than assumed from BSD-origin interfaces.

## `sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_osm_pci.c`
- Purpose: Linux PCI driver attachment/removal/suspend/resume layer for aic7xxx PCI HBAs.
- Important symbols/config: `ahc_linux_pci_id_table[]`, `aic7xxx_pci_driver`, `ahc_linux_pci_dev_probe/remove`, `ahc_linux_pci_inherit_flags`, memory-vs-IO mapping helpers, `ahc_pci_map_int()`.
- Dependencies/integration: uses Linux PCI core, `aic7xxx_pci.h` device IDs, and core probe/config path through `ahc_find_pci_device()`, `ahc_alloc()`, `ahc_pci_config()`, `ahc_linux_register_host()`.
- Notable behavior: probe enables bus mastering, negotiates DMA mask including optional 39-bit addressing, configures device through core PCI setup, and for multi-function chips inherits BIOS/primary-channel flags from function 0.
- Risks/study notes: resource mapping prefers MMIO but falls back to PIO after a register-access self-test; removal ordering disables interrupts before `ahc_free`; `ahc_pci_map_int()` returns negated `request_irq` error codes, so callers rely on that convention.

## `sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_pci.c`
- Purpose: chipset/product-specific PCI identification, EEPROM/termination handling, external SCB RAM probing, PCI error handling, and low-level PCI chip initialization.
- Important symbols/config: `ahc_pci_ident_table[]`, many `ahc_*_setup()` chip setup functions, `DEVCONFIG` bit definitions, `ahc_find_pci_device()`, `ahc_pci_config()`, `check_extport()`, `configure_termination()`, `ahc_probe_ext_scbram()`, `ahc_pci_test_register_access()`.
- Dependencies/integration: consumes IDs from `aic7xxx_pci.h`, EEPROM helpers from `aic7xxx_93cx6.h`, register macros/core services from `aic7xxx_inline.h` and `aic7xxx_osm.h`; feeds initialized state into generic `ahc_init()` and interrupt registration.
- Notable behavior: setup functions encode model-specific features/bugs/instruction RAM sizes; `ahc_pci_config()` restores/records config-space state, selects defaults vs SEEPROM policy, enables paging, and sets bus hooks `bus_intr`/`bus_chip_init`.
- Risks/study notes: hardware policy is highly conditional on chip revision, connector topology, and SEEPROM contents; external SRAM probing mutates hardware state and infers parity/timing support heuristically; cable/termination code is old and board-specific, so regressions likely cluster here when refactoring detection or power-management logic.

## `sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_pci.h`
- Purpose: packed 64-bit PCI/subsystem ID constants and masks for aic7xxx product detection.
- Important symbols/config: `ID_ALL_MASK`, `ID_DEV_VENDOR_MASK`, `ID_9005_GENERIC_MASK`, `ID_*` constants for AHA/AIC boards, SISL exclusion mask/ID.
- Dependencies/integration: consumed by `aic7xxx_osm_pci.c` ID tables and `aic7xxx_pci.c` identity matching; relies on `aiclib.h` ID-expansion macros.
- Risks/study notes: constants encode device/vendor/subdevice/subvendor in one 64-bit value, so understanding matching requires reading `ahc_compose_id()` and the masks together; easy place for silent mis-detection if IDs or masks are edited incorrectly.

## `sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_proc.c`
- Purpose: `/proc`-style introspection and SEEPROM write support for the Linux driver.
- Important symbols/config: `ahc_linux_show_info()`, `ahc_proc_write_seeprom()`, `ahc_dump_target_state()`, `ahc_dump_device_state()`, sync-rate formatting helpers.
- Dependencies/integration: uses transport state from core (`ahc_fetch_transinfo`, `ahc_controller_info`) plus Linux SCSI objects in `platform_data->starget`; SEEPROM write path depends on PCI/VL register layouts and checksum helpers.
- Notable behavior: info dump exposes EEPROM contents, target negotiation user/goal/current settings, and per-LUN queue statistics from `struct ahc_linux_device`.
- Risks/study notes: SEEPROM write path pauses the chip and writes raw `struct seeprom_config` images after checksum validation only; this is powerful but dangerous, and adapter-type handling is intentionally narrow.

## `sources/bpf-next/drivers/scsi/aic7xxx/aicasm/Makefile`
- Purpose: host-side build rules for `aicasm`, the sequencer firmware assembler used to generate driver code artifacts.
- Important symbols/config: `PROG=aicasm`, generated lexer/parser outputs in `OUTDIR`, `AICASM_CC` preferring `HOSTCC`, `AICASM_CFLAGS`, `LEX=flex`, `YACC=bison`, optional `DEBUG` enabling parser/scanner debug flags.
- Dependencies/integration: builds a userland tool, not kernel code; needs Berkeley DB headers via generated `aicdb.h`, plus flex/bison outputs from `.l` and `.y` sources.
- Risks/study notes: host environment sensitivity is high because it probes many possible `db_185.h` include paths; kernel CFLAGS are intentionally overridden, so this build path is separate from normal kernel object compilation assumptions.

## `sources/bpf-next/drivers/scsi/aic7xxx/aicasm/aicasm.c`
- Purpose: main program for the firmware assembler; parses assembly/macro input, manages scopes/patches/critical sections, and emits C arrays/listings/register metadata.
- Important symbols/config: global lists `seq_program`, `patches`, `cs_tailq`, `scope_stack`, CLI options `-o/-r/-p/-i/-l/-I/-d`, `back_patch()`, `output_code()`, `output_listing()`, `process_scope()`, `emit_patch()`.
- Dependencies/integration: depends on parser/scanner globals (`yyparse`, `yyin`, `yylineno`, `yyfilename`), symbol-table APIs, and instruction/scope definitions from `aicasm_*` headers.
- Notable behavior: converts parsed instructions into `seqprog[]`, patch-function wrappers, `patches[]`, and critical-section tables; listing mode can interactively ask for conditional patch outcomes.
- Risks/study notes: lots of global mutable state and fatal `stop()` exits; patch emission logic is depth-first and relies on `process_scope()` bookkeeping, so conditional assembly correctness lives here.

## `sources/bpf-next/drivers/scsi/aic7xxx/aicasm/aicasm.h`
- Purpose: shared declarations for the assembler front-end, including include-path tracking, global state, and constructors for instructions/scopes/critical sections.
- Important symbols/config: `path_entry`, `include_type`, globals like `search_path`, `scope_stack`, `patch_functions`, `prefix`, `patch_arg_list`, `versions`, `src_mode`, `dst_mode`.
- Dependencies/integration: pulls in local BSD queue macros from `../queue.h`; shared by assembler implementation, parser, macro expander, and symbol logic.
- Risks/study notes: many parser/runtime globals are declared here, reinforcing that `aicasm` is a classic single-process, single-parse global-state tool rather than a reentrant library.

## `sources/bpf-next/drivers/scsi/aic7xxx/aicasm/aicasm_insformat.h`
- Purpose: binary layout definitions for sequencer instruction encodings plus opcode constants.
- Important symbols/config: `struct ins_format1..6`, `union ins_formats`, `struct instruction`, opcode constants like `AIC_OP_*`, 16-bit/far-branch opcode encodings, endian-dependent bitfield layout.
- Dependencies/integration: used by parser/emitter to construct 32-bit sequencer instructions and by `aicasm.c` for byte output.
- Risks/study notes: bitfields are compiler/endian sensitive; the header explicitly branches on `__LITTLE_ENDIAN`, so generated code correctness depends on host compiler honoring these layouts consistently.

## `sources/bpf-next/drivers/scsi/aic7xxx/aicasm/aicasm_symbol.c`
- Purpose: symbol table implementation for the assembler, plus code generation of register/debug metadata.
- Important symbols/config: `symtable_open/close/get`, `symbol_create/delete`, `symlist_*`, `symtable_dump()`, register dump emitters, DB-backed `symtable`.
- Dependencies/integration: uses generated `aicdb.h` Berkeley DB compatibility API and definitions from `aicasm_symbol.h`/`aicasm.h`; `symtable_dump()` emits headers consumed by the driver build.
- Notable behavior: unresolved lookups auto-create `UNINITIALIZED` symbols; dump pass sorts registers/fields/constants/exported labels and generates both `#define`s and optional register pretty-printer functions.
- Risks/study notes: database stores raw pointers to heap objects, so lifetime is process-local only; symbol reference counts are incremented on every lookup and drive some “used/not used” reporting, not ownership.

## `sources/bpf-next/drivers/scsi/aic7xxx/aicasm/aicasm_symbol.h`
- Purpose: type system for assembler symbols, scopes, patches, macros, and critical sections.
- Important symbols/config: `symtype`, `amode_t`, `struct reg_info/field_info/const_info/alias_info/label_info/cond_info/macro_info`, `expression_t`, `scope_t`, `patch_info_t`, list typedefs.
- Dependencies/integration: shared schema for parser, symbol table, and emitter; uses local BSD queue macros.
- Risks/study notes: symbol union layout means code must switch on `symbol->type` correctly before accessing `info.*`; scope/patch structures are compact but central to conditional code elimination in generated sequencer output.

## `sources/bpf-next/drivers/scsi/aic7xxx/aiclib.h`
- Purpose: small shared utility/header layer with SCSI sense structures, disk geometry helper, byte extraction helper, and PCI ID-table construction macros.
- Important symbols/config: `struct scsi_sense`, `struct scsi_sense_data`, `aic_sector_div()`, `scsi_4btoul()`, `ID_C`, `ID2C`, `ID16`.
- Dependencies/integration: used by both runtime driver code and PCI ID table construction; sense struct is referenced in autosense handling and IU parsing.
- Risks/study notes: mixes protocol structs and build-time macros; `aic_sector_div()` depends on kernel `sector_div` calling convention and mutates the `capacity` argument copy.

## `sources/bpf-next/drivers/scsi/aic7xxx/cam.h`
- Purpose: CAM compatibility definitions carried into the Linux port, mainly status codes, async event codes, and simple data-direction flags.
- Important symbols/config: `cam_status` enum, `ac_code` enum, `ccb_flags`, wildcard constants `CAM_*_WILDCARD`.
- Dependencies/integration: transaction status values are packed into `scsi_cmnd->result` via wrappers in `aic7xxx_osm.h`; async event codes drive `ahc_send_async()`.
- Risks/study notes: status mapping is cross-platform compatibility glue, not native Linux API; understanding completions requires following both CAM status and later translation to Linux `DID_*` in `ahc_linux_queue_cmd_complete()`.

## `sources/bpf-next/drivers/scsi/aic7xxx/queue.h`
- Purpose: bundled BSD-style intrusive container macro library used pervasively by both driver core and assembler tooling.
- Important symbols/config: `SLIST`, `STAILQ`, `LIST`, `TAILQ`, `CIRCLEQ` declarations and mutation/traversal macros.
- Dependencies/integration: foundational for SCB queues, patch/scope lists, symbol lists, and more across this subtree.
- Risks/study notes: macro-heavy intrusive containers have no type safety and can be hard to debug; many algorithms in this codebase assume exact BSD queue semantics, so swapping implementations would be risky.

## `sources/bpf-next/drivers/scsi/aic7xxx/scsi_iu.h`
- Purpose: definitions for SCSI status information units and task-management IU constants.
- Important symbols/config: `struct scsi_status_iu_header`, `SIU_SNSVALID`, `SIU_RSPVALID`, `SIU_PKTFAIL_*`, `SIU_SENSE_OFFSET()`, `SIU_TASKMGMT_*`.
- Dependencies/integration: relies on `scsi_4btoul()` from `aiclib.h` for length/code decoding; relevant to packetized/IU-capable transports.
- Risks/study notes: layout is wire-format oriented with variable-length trailing fields; consumers must compute offsets carefully from flags and embedded big-endian lengths.

## `sources/bpf-next/drivers/scsi/aic7xxx/scsi_message.h`
- Purpose: constants for classic parallel SCSI message bytes and extended negotiation options.
- Important symbols/config: queue tag messages, identify-message helpers, WDTR/SDTR/PPR lengths, PPR option bits like `MSG_EXT_PPR_DT_REQ`, `MSG_EXT_PPR_QAS_REQ`, `MSG_EXT_PPR_IU_REQ`.
- Dependencies/integration: used by negotiation/setup code in `aic7xxx_osm.c` and PCI/core logic when setting width/period/DT options.
- Risks/study notes: this is protocol vocabulary only; actual support is uneven, and `aic7xxx_osm.c` explicitly warns that IU/QAS setters are disabled because lower layers do not really support them.

## `sources/bpf-next/drivers/scsi/aic94xx/Kconfig`
- Purpose: Kconfig entry for the separate aic94xx SAS/SATA driver, not the legacy aic7xxx parallel SCSI stack.
- Important symbols/config: `SCSI_AIC94XX` tristate depends on `PCI && HAS_IOPORT`, selects `SCSI_SAS_LIBSAS` and `FW_LOADER`; `AIC94XX_DEBUG` bool defaults `y`.
- Dependencies/integration: build-time only; controls whether `drivers/scsi/aic94xx/Makefile` objects are compiled and whether debug macros are enabled.
- Risks/study notes: default-on debug option can materially change logging/noise in enabled builds; this file shows the subtree includes a second, newer Adaptec driver family.

## `sources/bpf-next/drivers/scsi/aic94xx/Makefile`
- Purpose: kernel object composition for the aic94xx SAS/SATA driver.
- Important symbols/config: `ccflags-$(CONFIG_AIC94XX_DEBUG)` adds `-DASD_DEBUG -DASD_ENTER_EXIT`; `aic94xx-y` lists component objects like `aic94xx_hwi.o`, `aic94xx_seq.o`, `aic94xx_tmf.o`.
- Dependencies/integration: tied directly to `CONFIG_SCSI_AIC94XX`; this is the module aggregation point for the aic94xx implementation.
- Risks/study notes: reveals subsystem shape only; `aic94xx_seq.o` suggests separate sequencer/microcode machinery analogous in spirit to aic7xxx, but no deeper inference is justified from this file alone.
