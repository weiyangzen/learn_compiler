## `sources/bpf-next/drivers/scsi/nsp32.c`
- **Purpose:** Main PCI/CardBus low-level SCSI HBA driver for NinjaSCSI-32Bi/UDE. It owns PCI matching, host registration, EEPROM parsing, synchronous negotiation (SDTR), scatter/gather DMA setup, interrupt handling, reset/error paths, and `/proc` info reporting.
- **Important symbols/config:** `nsp32_pci_table`, `nsp32_template`, module params `trans_mode`, `auto_param`, `disc_priv`, sync tables `nsp32_sync_table_*`, DMA-backed `nsp32_autoparam`, and the main state machine helpers such as `nsp32_queuecommand_lck`, `do_nsp32_isr`, `nsp32_msgin_occur`, `nsp32_busfree_occur`, `nsp32_analyze_sdtr`, `nsp32_detect`, `nsp32_probe`.
- **Dependencies/integration:** Built on Linux PCI, DMA, and SCSI midlayer APIs; register access comes from `nsp32_io.h`, layout/constants from `nsp32.h`, and optional debug helpers from `nsp32_debug.c`. It registers a `pci_driver`, allocates a `Scsi_Host`, then exposes queuecommand/EH hooks to the SCSI core.
- **Risks:** `nsp32_data_base` is a global probe/detect scratch object, so multi-adapter behavior looks fragile. `NSP32_TRANSFER_MMIO/PIO` exist but effective operation is bus-master-centric, with some PIO paths stubbed/commented out. `nsp32_setup_sg_table()` does not visibly set `cur_lunt->sg_num`, while later recovery code uses it. `nsp32_adjust_busfree()` updates `data->cur_entry`, but `RESTORE_POINTERS` rebuilds `SGT_ADR` from `cur_lunt->cur_entry`, suggesting split state. `nsp32_msgin_occur()` comments say “use DATA_WITH_ACK” but reads `SCSI_DATA_IN`.
- **Study notes:** The core execution model is “program AutoSCSI sequencer, then repair corner cases in IRQ context.” Read in this order: probe/detect/init, queuecommand/selection, interrupt dispatcher, message/busfree handlers, then SDTR negotiation and EEPROM readers.

## `sources/bpf-next/drivers/scsi/nsp32.h`
- **Purpose:** Central hardware/software contract for the PCI/CardBus driver: PCI IDs, register map, bitfields, DMA structure layouts, per-target/per-LUN state, timing constants, and helper macros.
- **Important symbols/config:** Register definitions such as `IRQ_STATUS`, `TRANSFER_CONTROL`, `SCSI_EXECUTE_PHASE`; protocol constants like `SDTR_*`, `ASYNC_OFFSET`, `TO_SYNCREG`; DMA structs `nsp32_sgtable`, `nsp32_sglun`, `nsp32_autoparam`; runtime structs `nsp32_lunt`, `nsp32_target`, `nsp32_hw_data`.
- **Dependencies/integration:** Consumed directly by `nsp32.c`, `nsp32_io.h`, and `nsp32_debug.c`. The packed little-endian DMA structs are ABI-relevant because firmware/ASIC DMA reads them exactly as laid out.
- **Risks:** `NSP32_SG_TABLE_SIZE` is computed from `sizeof(nsp32_sgtable) * NSP32_SG_SIZE * MAX_TARGET * MAX_LUN`, but each `nsp32_sglun` actually contains `NSP32_SG_SIZE + 1` entries, so the size macro appears short by one entry per LUN. Several booleans and comments use inverted “0 means enabled/default” semantics, which matches some call sites but is easy to misread.
- **Study notes:** This file is the best place to decode the state machine in `nsp32.c`; keep the register and execute-phase bits open while reading ISR and message handling code.

## `sources/bpf-next/drivers/scsi/nsp32_debug.c`
- **Purpose:** Optional debug-only instrumentation: SCSI opcode pretty-printing, bus-phase/AutoSCSI-phase decoding, and a full register dump helper.
- **Important symbols/config:** Opcode tables `group_*_commands`, `show_command()`, `show_busphase()`, `show_autophase()`, and `nsp32_print_register()`.
- **Dependencies/integration:** Included directly from `nsp32.c` only when `NSP32_DEBUG` is defined; depends on `nsp32.h` register constants and `nsp32_io.h` accessors.
- **Risks:** The `commands[]` table mixes real pointers with small integer sentinel values cast to pointers (`RESERVED_GROUP`, `VENDOR_GROUP`), which is debug-only but type-unsafe and non-idiomatic. Output is `printk`-heavy and can perturb timing on an already timing-sensitive driver.
- **Study notes:** Useful for understanding intended SCSI phase sequencing; especially helpful when mapping `SCSI_EXECUTE_PHASE` bits back to human-readable events.

## `sources/bpf-next/drivers/scsi/nsp32_io.h`
- **Purpose:** Inline register access layer for port I/O, MMIO, indexed-register access, and FIFO block transfers.
- **Important symbols/config:** `nsp32_write{1,2,4}`, `nsp32_read{1,2,4}`, `nsp32_index_*`, `nsp32_mmio_*`, and FIFO helpers like `nsp32_fifo_read()`/`nsp32_fifo_write()`.
- **Dependencies/integration:** Used by the PCI driver and debug file; relies on Linux inb/outb/readl/writel primitives and `NSP32_MMIO_OFFSET` from `nsp32.h`.
- **Risks:** MMIO helpers use raw pointer casting and `volatile` rather than `__iomem`-typed wrappers, and port/MMIO access paths are duplicated rather than abstracted behind one runtime-selected interface. The main driver mostly uses port-I/O helpers, so MMIO helpers are present but not the dominant execution path in visible code.
- **Study notes:** Indexed access is central: write the logical register to `INDEX_REG`, then read/write `DATA_REG_*`. That pattern explains many otherwise odd register sequences in `nsp32.c`.

## `sources/bpf-next/drivers/scsi/pcmcia/Kconfig`
- **Purpose:** Kconfig menu for low-level PCMCIA SCSI adapters.
- **Important symbols/config:** `SCSI_LOWLEVEL_PCMCIA` gates the submenu; per-driver symbols include `PCMCIA_AHA152X`, `PCMCIA_FDOMAIN`, `PCMCIA_NINJA_SCSI`, `PCMCIA_QLOGIC`, and `PCMCIA_SYM53C500`.
- **Dependencies/integration:** Enforces that these drivers are only available when both `SCSI` and `PCMCIA` are enabled, and further constrains the submenu to module builds (`&& m`).
- **Risks:** The “drivers have problems when build in, so require modules” condition is architectural policy baked into config, which matters if analyzing why these objects never appear built-in.
- **Study notes:** `PCMCIA_NINJA_SCSI` is the relevant switch for the 16-bit `nsp_cs` path; the PCI/CardBus `nsp32` driver is outside this submenu.

## `sources/bpf-next/drivers/scsi/pcmcia/Makefile`
- **Purpose:** Build rules for PCMCIA SCSI drivers.
- **Important symbols/config:** `ccflags-y := -I $(srctree)/drivers/scsi` pulls parent-driver headers into scope; object selections are keyed off the Kconfig symbols above.
- **Dependencies/integration:** `aha152x_cs` is a multi-object module (`aha152x_stub.o` + `aha152x_core.o`), `qlogic_cs` is also split, while `fdomain_cs`, `nsp_cs`, and `sym53c500_cs` are single compilation units.
- **Risks:** The extra include path shows that some PCMCIA stubs directly reuse generic SCSI core source from the parent directory; changes there can affect module builds indirectly.
- **Study notes:** This file is the quickest way to see which wrappers are thin front-ends versus standalone driver implementations.

## `sources/bpf-next/drivers/scsi/pcmcia/aha152x_core.c`
- **Purpose:** Build wrapper that compiles the generic `aha152x.c` core in PCMCIA mode.
- **Important symbols/config:** Defines `AHA152X_PCMCIA` and `AHA152X_STAT` before including `aha152x.c`.
- **Dependencies/integration:** No standalone logic; it reuses the shared Adaptec core with compile-time feature switches.
- **Risks:** Behavior is largely hidden in the included file, so this unit’s ABI/logic changes track `aha152x.c` rather than local code.
- **Study notes:** Treat this as a configuration shim, not a driver implementation.

## `sources/bpf-next/drivers/scsi/pcmcia/aha152x_stub.c`
- **Purpose:** PCMCIA attachment/lifecycle layer for AHA152X-compatible cards.
- **Important symbols/config:** Module params `host_id`, `reconnect`, `parity`, `synchronous`, `reset_delay`, `ext_trans`; lifecycle entry points `aha152x_probe`, `aha152x_config_cs`, `aha152x_release_cs`, `aha152x_resume`; device table `aha152x_ids`.
- **Dependencies/integration:** Uses PCMCIA CIS/resource APIs and hands a filled `struct aha152x_setup` to generic core hooks `aha152x_probe_one()`, `aha152x_release()`, and `aha152x_host_reset_host()`.
- **Risks:** Cleanup assumes `aha152x_release(info->host)` is safe across partial init/failure paths. Resource shaping is simple and card-specific quirks are mostly encoded in config-window selection, so misreported CIS resources would be hard to recover from.
- **Study notes:** This is a conventional “bus glue” file: card detect/config here, transport protocol in the generic AHA core.

## `sources/bpf-next/drivers/scsi/pcmcia/fdomain_cs.c`
- **Purpose:** Minimal PCMCIA wrapper for Future Domain-compatible SCSI cards.
- **Important symbols/config:** `fdomain_config_check`, `fdomain_probe`, `fdomain_remove`, and device IDs `fdomain_ids`.
- **Dependencies/integration:** Delegates real controller logic to `fdomain_create()`/`fdomain_destroy()` from `fdomain.h`, after acquiring PCMCIA I/O and enabling the socket.
- **Risks:** Almost all behavior is external; this wrapper mainly trusts the generic core once resources are assigned. Manual `request_region()`/`release_region()` sits on top of PCMCIA-assigned resources, so ownership layering is worth checking if refactoring.
- **Study notes:** Good contrast with `nsp_cs.c`: this file is intentionally thin and offloads nearly everything.

## `sources/bpf-next/drivers/scsi/pcmcia/nsp_cs.c`
- **Purpose:** Full 16-bit PCMCIA NinjaSCSI-3 / NinjaSCSI-32Bi driver. It implements card configuration, host registration, selection/arbitration, synchronous negotiation, PIO/MMIO FIFO data paths, interrupt sequencing, reset handling, and proc-style info.
- **Important symbols/config:** Module params `nsp_burst_mode` and `free_ports`; host template `nsp_driver_template`; global glue `nsp_data_base`; hardware flow in `nsphw_init`, `nsphw_start_selection`, `nspintr`, `nsp_pio_read`, `nsp_pio_write`, `nsp_nexus`, `nsp_analyze_sdtr`, and PCMCIA lifecycle functions `nsp_cs_probe/config/release/suspend/resume`.
- **Dependencies/integration:** Uses `nsp_cs.h` for register/state definitions, `nsp_io.h` for accessors, `nsp_message.c` for message phases, and optional `nsp_debug.c`. Integrates directly with PCMCIA socket services and the SCSI midlayer.
- **Risks:** `nsp_data_base` is global mutable state used as probe/detect glue, which looks unsafe for multiple simultaneous adapters. Data transfer uses direct CPU access (`sg_virt`, PIO/MMIO) with no DMA mapping layer. `free_ports` can intentionally release claimed I/O regions while the driver still uses them. The driver is heavily polling/timing-driven, with several “quirk” comments acknowledging hardware oddities.
- **Study notes:** The runtime model is older and more manual than `nsp32`: command-private `struct scsi_pointer` state is mutated phase by phase, and message/PIO flows are tightly interleaved with IRQ handling.

## `sources/bpf-next/drivers/scsi/pcmcia/nsp_cs.h`
- **Purpose:** Header for the 16-bit PCMCIA NinjaSCSI driver: register map, phase encodings, per-command/per-host state, and prototypes.
- **Important symbols/config:** Register/bit definitions like `IRQSTATUS_*`, `SCSIBUSCTRL`, `TRANSFERMODE`, phase macros `BUSPHASE_*`, state enums `enum _scsi_phase`, `enum _burst_mode`, and runtime structs `sync_data`, `nsp_hw_data`, `scsi_info_t`.
- **Dependencies/integration:** Shared by `nsp_cs.c`, `nsp_io.h`, `nsp_message.c`, and `nsp_debug.c`. The structure layout determines what `scsi_cmd_priv()` and `host->hostdata` contain at runtime.
- **Risks:** The design assumes legacy `struct scsi_pointer` use and direct scatterlist virtual access. `MmioAddress` is stored as `unsigned long`, not `void __iomem *`, matching the older style in `nsp_io.h`.
- **Study notes:** Keep this open while reading `nspintr()`: phase transitions and FIFO mode bits are much easier to decode from the macros here.

## `sources/bpf-next/drivers/scsi/pcmcia/nsp_debug.c`
- **Purpose:** Debug-only tracing for the 16-bit NinjaSCSI PCMCIA driver.
- **Important symbols/config:** Same opcode pretty-printers as `nsp32_debug.c`, plus `show_phase()` for the driver’s own phase enum and `show_message()` for `MsgBuffer`.
- **Dependencies/integration:** Included only under `NSP_DEBUG`; depends on `nsp_cs.h` symbols and `nsp_cs.c` state conventions.
- **Risks:** `show_phase()` calls `nsp_scsi_pointer(SCpnt)`, which is not defined in the visible subset; debug builds therefore depend on some external or missing helper. As with the PCI debug file, heavy `printk()` use can distort timing.
- **Study notes:** Best used to map the older hand-rolled phase machine rather than the hardware bus phase itself.

## `sources/bpf-next/drivers/scsi/pcmcia/nsp_io.h`
- **Purpose:** Inline I/O helpers for the 16-bit NinjaSCSI driver, covering basic port access, indexed registers, FIFO block transfers, and MMIO FIFO helpers.
- **Important symbols/config:** `nsp_write`, `nsp_read`, `nsp_index_read/write`, FIFO helpers `nsp_fifo{8,16,32}_{read,write}`, and MMIO functions like `nsp_mmio_fifo32_read`.
- **Dependencies/integration:** Used by `nsp_cs.c` and debug/message code; relies on register constants from `nsp_cs.h`.
- **Risks:** MMIO helpers use raw pointer arithmetic/casts and omit `__iomem` typing. The same hardware is exposed through several access styles, so correctness depends on the caller choosing a mode consistent with transfer setup.
- **Study notes:** The driver dynamically picks between `MODE_IO8`, `MODE_IO32`, and `MODE_MEM32`; this header contains the actual primitives behind those choices.

## `sources/bpf-next/drivers/scsi/pcmcia/nsp_message.c`
- **Purpose:** Message-in/message-out handling for the 16-bit NinjaSCSI driver.
- **Important symbols/config:** `nsp_message_in()` and `nsp_message_out()`, both built around polling because the hardware only interrupts on phase changes, not every message byte.
- **Dependencies/integration:** Called from `nspintr()` in `nsp_cs.c`; uses `MsgBuffer`, `MsgLen`, `nsp_expect_signal()`, `nsp_negate_signal()`, and `nsp_xfer()`.
- **Risks:** Message handling is bounded by fixed `MSGBUF_SIZE`, with no dynamic expansion. The logic is intentionally hardware-quirk-driven, so it assumes specific timing/phase behavior from the adapter.
- **Study notes:** This file explains why `nsp_cs.c` keeps explicit message buffers and phase polling instead of relying purely on IRQ-driven byte transfers.

## `sources/bpf-next/drivers/scsi/pcmcia/qlogic_stub.c`
- **Purpose:** PCMCIA front-end for QLogic FAS408-based cards.
- **Important symbols/config:** `INT_TYPE` is fixed to `0` for PCMCIA signaling, host template `qlogicfas_driver_template`, wrapper functions `qlogic_detect`, `qlogic_probe/config/release/resume`, and device table `qlogic_ids`.
- **Dependencies/integration:** Reuses generic logic from `../qlogicfas408.h` and the SCSI midlayer; PCMCIA code just provisions resources, applies a few vendor-specific register pokes, and requests IRQs.
- **Risks:** `info->manf_id` is used in `qlogic_config()` and `qlogic_resume()` but is never assigned in visible code, so the manufacturer-specific quirk path appears dead or uninitialized. Resource and IRQ cleanup assume `info->host` is valid after probe success.
- **Study notes:** Another bus-glue file; the key local behavior is the vendor quirk and alternate base-offset handling for 32-byte I/O windows.

## `sources/bpf-next/drivers/scsi/pcmcia/sym53c500_cs.c`
- **Purpose:** Standalone PCMCIA SCSI driver for newer Bus Toaster-style cards using the Symbios 53c500 controller.
- **Important symbols/config:** Tunables `SYM53C500_DEBUG`, `VERBOSE_SYM53C500_DEBUG`, `USE_FAST_PIO`; per-host state `struct sym53c500_data`; interrupt handler `SYM53C500_intr`; PIO engines `SYM53C500_pio_read/write`; sysfs attribute `fast_pio`; host template `sym53c500_driver_template`.
- **Dependencies/integration:** Uses PCMCIA socket services and the SCSI midlayer directly, without a separate shared core. Scatter/gather data movement is done via `sg_virt()` and PIO.
- **Risks:** Single-command model via `current_SC` means no parallel command handling. Manual `release_region()` calls appear even though the visible config path does not explicitly `request_region()`, so resource ownership is potentially mismatched. Message handling is simple and rejects some target messages with ATN rather than richer recovery.
- **Study notes:** This driver is useful as a compact example of a phase-driven SCSI PIO state machine, and the `fast_pio` sysfs knob is the main visible runtime tuning hook.

## `sources/bpf-next/drivers/scsi/pm8001/Makefile`
- **Purpose:** Build rules for the PM8001 SAS/SATA HBA driver.
- **Important symbols/config:** Produces the aggregate `pm80xx.o` when `CONFIG_SCSI_PM8001` is enabled; adds a local include path specifically for `pm80xx_tracepoints.o`.
- **Dependencies/integration:** The module is split across init, SAS transport, control, hardware-interface, and tracepoint compilation units.
- **Risks:** The tracepoint object has a custom include flag, so tracepoint-related refactors can silently depend on this per-object build rule.
- **Study notes:** This file only establishes composition; actual chip access details in the provided subset live in `pm8001_chips.h`.

## `sources/bpf-next/drivers/scsi/pm8001/pm8001_chips.h`
- **Purpose:** Low-level MMIO/PBAR helper layer for the PM8001 driver family.
- **Important symbols/config:** `pm8001_read_32`, `pm8001_write_32`, controller accessors `pm8001_cr32`/`pm8001_cw32`, generic MMIO helpers `pm8001_mr32`/`pm8001_mw32`, and `get_pci_bar_index()`.
- **Dependencies/integration:** Intended for use by the PM8001 HBA implementation files referenced in the Makefile; depends on `struct pm8001_hba_info` having an `io_mem[bar].memvirtaddr` mapping.
- **Risks:** `pm8001_read_32()` and `pm8001_write_32()` use raw pointer dereference rather than `readl`/`writel`, so they rely on normal memory semantics rather than explicit MMIO barriers. `pm8001_write_32()` also does pointer arithmetic on `void *`, which is a GNU C extension. `get_pci_bar_index()` hard-codes PCI config BAR offsets to internal indices.
- **Study notes:** Distinguish the raw-memory helpers from the barrier-aware MMIO helpers: that difference matters when tracking ordering assumptions in the PM8001 hardware interface code.
