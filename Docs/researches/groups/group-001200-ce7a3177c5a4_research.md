## `sources/bpf-next/drivers/comedi/comedi_pcmcia.c`
- Purpose: small COMEDI/PCMCIA glue layer that translates `comedi_device->hw_dev` into `struct pcmcia_device`, handles standard enable/disable flow, and wraps COMEDI auto-config/unconfig for PCMCIA probe/remove paths.
- Key symbols: `comedi_to_pcmcia_dev()`, `comedi_pcmcia_enable()`, `comedi_pcmcia_disable()`, `comedi_pcmcia_auto_config()`, `comedi_pcmcia_driver_register()`. Default config validation is `comedi_pcmcia_conf_check()`, which rejects `config_index == 0` and otherwise calls `pcmcia_request_io()`.
- Dependencies: COMEDI core (`comedi_auto_config()`, `comedi_driver_register()`), PCMCIA core (`pcmcia_loop_config()`, `pcmcia_enable_device()`, `pcmcia_register_driver()`), and `dev->hw_dev` having been set to the embedded `struct device` inside a `pcmcia_device`.
- Integration role: low-level PCMCIA COMEDI drivers set `config_flags`, call `comedi_pcmcia_enable()` during attach, and use the register/unregister helpers in module init/exit.
- Risks: wrong `hw_dev` type silently breaks `to_pcmcia_dev()` assumptions; callers must call `comedi_pcmcia_disable()` on failures after resource requests; callback semantics for `conf_check` are strict.

## `sources/bpf-next/drivers/comedi/comedi_usb.c`
- Purpose: USB-side COMEDI glue for converting `hw_dev` into USB objects, auto-configuring COMEDI devices from USB probe/disconnect, and coordinating dual registration of COMEDI and USB drivers.
- Key symbols: `comedi_to_usb_interface()`, `comedi_to_usb_dev()`, `comedi_usb_auto_config()`, `comedi_usb_auto_unconfig()`, `comedi_usb_driver_register()`, `comedi_usb_driver_unregister()`.
- Dependencies: COMEDI core plus USB core (`usb_register()`, `usb_deregister()`, `interface_to_usbdev()`); assumes `dev->hw_dev` points at the `struct device` inside a `usb_interface`.
- Integration role: low-level USB COMEDI drivers use these wrappers from their `probe`/`disconnect` and module init/exit paths, passing optional `context` through to `auto_attach`.
- Risks: same type-assumption hazard as PCMCIA glue; no extra resource management here, so low-level USB drivers must handle device-specific teardown correctly.

## `sources/bpf-next/drivers/comedi/drivers.c`
- Purpose: central COMEDI driver/core support file for device attachment, auto-configuration, driver registration, subdevice allocation, async bookkeeping, generic helpers, and detach cleanup.
- Key symbols:
  - Registration/attach: `comedi_driver_register()`, `comedi_driver_unregister()`, `comedi_device_attach()`, `comedi_auto_config()`, `comedi_auto_unconfig()`.
  - Resource helpers: `comedi_set_hw_dev()`, `comedi_alloc_devpriv()`, `comedi_alloc_subdevices()`, `comedi_alloc_subdev_readback()`, `comedi_load_firmware()`, `comedi_check_request_region()`, `comedi_legacy_detach()`.
  - Async/data-path helpers: `comedi_timeout()`, `comedi_dio_insn_config()`, `comedi_dio_update_state()`, `comedi_bytes_per_scan*()`, `comedi_nscans_left()`, `comedi_nsamples_left()`, `comedi_inc_scan_progress()`, `comedi_handle_events()`, `comedi_readback_insn_read()`.
- Dependencies: broad COMEDI internal API (`comedi_internal.h`, buffer/minor allocation, event handling), kernel resource APIs, firmware loader, lockdep, and driver-provided `attach`/`auto_attach`/`detach` hooks.
- Integration role: this is the hub every low-level COMEDI driver relies on. `comedi_device_postconfig()` normalizes subdevices after driver setup, adds default handlers, initializes async buffers, and marks the device attached.
- Risks:
  - Several helpers assume caller locking (`dev->mutex`, `attach_lock`) and running-state reference helpers are obeyed.
  - `comedi_device_postconfig()` rejects malformed async subdevices late, so attach bugs surface after much setup.
  - Manual attach path (`comedi_device_attach`) depends on board-name matching via `comedi_recognize()` and driver-maintained metadata layout (`board_name`, `offset`, `num_names`).

## `sources/bpf-next/drivers/comedi/drivers/8255.c`
- Purpose: standalone COMEDI driver for one or more classic 8255 digital I/O chips manually configured via `comedi_config`.
- Key symbols: `dev_8255_attach()`, `dev_8255_detach()`, `subdev_8255_io_init()`, `subdev_8255_regbase()`. It interprets each nonzero `it->options[i]` as an 8255 I/O base.
- Dependencies: generic 8255 support from `comedi_8255.h`, COMEDI region helper `__comedi_check_request_region()`, and legacy manual attach infrastructure.
- Integration role: creates one COMEDI subdevice per chip; multifunction board drivers can instead use the generic 8255 helper directly rather than this standalone wrapper.
- Risks: partial attach failure needs manual `release_region()` because the generic detach path cannot recover per-subdevice I/O bases until `subdev_8255_io_init()` succeeds; alignment requirement is hard-coded to 4 bytes.

## `sources/bpf-next/drivers/comedi/drivers/8255_pci.c`
- Purpose: PCI auto-config wrapper for boards whose digital I/O is exposed as one or more 8255-compatible blocks.
- Key symbols: `pci_8255_boardinfo`, `pci_8255_boards[]`, `pci_8255_mite_init()`, `pci_8255_auto_attach()`, PCI ID table, `module_comedi_pci_driver(...)`.
- Dependencies: COMEDI PCI glue (`comedi_to_pci_dev()`, `comedi_pci_enable()`, `comedi_pci_auto_config()`), generic 8255 init (`subdev_8255_mm_init()` / `subdev_8255_io_init()`), and optional NI MITE window programming.
- Integration role: maps BAR-selected DIO space, allocates 1/2/4 subdevices according to board metadata, and exposes each 8255 as a 24-channel subdevice.
- Risks: board description is data-driven; wrong `dio_badr` or `has_mite` metadata breaks all access. `subdev_8255_io_init()` is given offsets relative to `dev->iobase`, so correctness depends on helper semantics for base address handling.

## `sources/bpf-next/drivers/comedi/drivers/Makefile`
- Purpose: build manifest for individual COMEDI drivers and helper modules.
- Important configuration: `obj-$(CONFIG_...) += ...` ties each driver to a Kconfig symbol; `ccflags-$(CONFIG_COMEDI_DEBUG) := -DDEBUG` enables debug builds. `CONFIG_COMEDI_8255_SA` builds standalone `8255.o`, `CONFIG_COMEDI_8255_PCI` builds `8255_pci.o`, `CONFIG_COMEDI_TESTS` descends into `tests/`.
- Dependencies: the file expresses build-time integration only; notable shared modules include `comedi_8254.o`, `comedi_8255.o`, `mite.o`, `ni_routing` multi-object aggregation, and `addi_watchdog.o`.
- Integration role: shows which files in this subset are helper libraries versus end-user drivers, and which drivers are bus-specific (ISA/PCI/PCMCIA/USB).
- Risks/study notes: symbol names are the authoritative build switches; some drivers depend on helper objects from the same directory rather than being fully standalone.

## `sources/bpf-next/drivers/comedi/drivers/addi_apci_1032.c`
- Purpose: PCI driver for ADDI-DATA APCI-1032, modeled as a 32-channel DI subdevice plus an optional async change-of-state interrupt subdevice.
- Key symbols: register map macros `APCI1032_*`, private state `struct apci1032_private`, COS handlers `apci1032_cos_insn_config()`, `apci1032_cos_cmdtest()`, `apci1032_cos_cmd()`, IRQ handler `apci1032_interrupt()`, and `apci1032_reset()`.
- Dependencies: COMEDI PCI glue, AMCC S5933 interrupt status (`amcc_s5933.h`), async buffer/event APIs.
- Integration role: `auto_attach` enables PCI, maps BAR0/1 I/O, optionally requests IRQ, creates subdevice 0 for synchronous DI reads and subdevice 1 for interrupt-driven COS samples via `dev->read_subdev`.
- Risks:
  - COS configuration uses bit-shifted masks without explicit restriction to channels 0-15 beyond board docs.
  - Interrupt path disables/re-enables board interrupt around sampling; behavior depends on hardware latching.
  - If IRQ request fails, COS subdevice is silently disabled (`COMEDI_SUBD_UNUSED`).

## `sources/bpf-next/drivers/comedi/drivers/addi_apci_1500.c`
- Purpose: driver for APCI-1500 boards exposing digital inputs with pattern-trigger interrupts, digital outputs, and 3 Z8536-based counter/timer/watchdog channels.
- Key symbols: Z8536 access/reset helpers (`z8536_read/write/reset`), interrupt flow `apci1500_interrupt()`, async DI trigger configuration `apci1500_di_cfg_trig()`, start trigger `apci1500_di_inttrig_start()`, timer control via `apci1500_timer_insn_config()/read()/write()`.
- Dependencies: COMEDI PCI core, AMCC S5933 interrupt bridge, Z8536 register definitions, COMEDI DIO helper `comedi_dio_update_state()`.
- Integration role: `auto_attach` builds 3 subdevices: DI (optionally async with IRQ), DO, and timer/watchdog. Pattern-detection logic is programmed through `INSN_CONFIG_DIGITAL_TRIG` before async command start.
- Risks:
  - Trigger semantics are board-specific and dense: `start_arg` encodes AND/OR mode combinations for ports A/B.
  - Counter/timer emulation maps Z8536 features onto 8254-style modes; that translation is partial and may be subtle.
  - Internal diagnostic bits share Port B; IRQ status mixes digital events with voltage/short-circuit faults.

## `sources/bpf-next/drivers/comedi/drivers/addi_apci_1516.c`
- Purpose: compact family driver for APCI-1016/1516/2016 boards with varying DI/DO mix and optional watchdog.
- Key symbols: `apci1516_boardinfo`, `apci1516_boardtypes[]`, DI/DO `insn_bits`, `apci1516_reset()`, watchdog hookup through `addi_watchdog_init()`.
- Dependencies: COMEDI PCI glue and shared watchdog helper.
- Integration role: data-driven `auto_attach` selects channel counts from PCI ID context, allocates exactly 3 subdevices (DI, DO, watchdog) and marks absent features as `COMEDI_SUBD_UNUSED`.
- Risks: reset clears outputs only when watchdog-equipped; DIO width is board-specific, so callers must use the correct PCI ID-derived layout.

## `sources/bpf-next/drivers/comedi/drivers/addi_apci_1564.c`
- Purpose: feature-rich APCI-1564 driver covering 32 DI, 32 DO, COS interrupts, watchdog, 12-bit timer, 3 counters, and 2 diagnostic inputs, with support for two PLD I/O-map revisions.
- Key symbols: revision-sensitive BAR layout macros, `struct apci1564_private`, `apci1564_reset()`, IRQ handler `apci1564_interrupt()`, COS config/cmd/cancel, timer and counter `insn_*` handlers.
- Dependencies: COMEDI PCI, shared ADDI timer/counter/watchdog register definitions (`addi_tcw.h`, `addi_watchdog.h`), IRQ/event APIs.
- Integration role: `auto_attach` reads EEPROM revision bits to choose address map, requests IRQ, then exposes 7 subdevices: DI, DO, COS/IRQ, timer, counters, watchdog, diagnostics.
- Risks:
  - Timer and counter interfaces contain explicit FIXME notes: timebase semantics and counter modes are only partially understood and raw values may leak through.
  - COS masks are post-clamped to channels `[19:4]`; mis-shifted userspace masks get truncated rather than rejected.
  - Shared `dev->read_subdev` carries event word plus input snapshot; consumers need board-specific bit decoding.

## `sources/bpf-next/drivers/comedi/drivers/addi_apci_16xx.c`
- Purpose: TTL digital I/O driver for APCI-1648/APCI-1696, implemented as 32-channel COMEDI DIO subdevices.
- Key symbols: register macros `APCI16XX_IN/OUT/DIR_REG(x)`, `apci16xx_insn_config()`, `apci16xx_dio_insn_bits()`, `apci16xx_boardtypes[]`.
- Dependencies: COMEDI PCI core and generic DIO helpers (`comedi_dio_insn_config()`, `comedi_dio_update_state()`).
- Integration role: `auto_attach` derives number of 32-channel subdevices from board metadata and initializes per-subdevice direction registers to all-input.
- Risks: direction is configured in 8-bit port groups via masks selected from channel number; callers expecting single-bit direction changes will still reprogram an entire port.

## `sources/bpf-next/drivers/comedi/drivers/addi_apci_2032.c`
- Purpose: driver for APCI-2032, a 32-channel DO board with watchdog and optional async interrupt reporting for two hardware error sources (`VCC`, `CC`).
- Key symbols: `struct apci2032_int_private`, DO and interrupt `insn_bits`, async command functions `apci2032_int_cmdtest/cmd/cancel`, `apci2032_interrupt()`, `apci2032_reset()`.
- Dependencies: COMEDI PCI, shared watchdog helper, async buffer/event APIs.
- Integration role: creates DO subdevice, watchdog subdevice, and a DI-like interrupt-status subdevice; if IRQ is available, the latter becomes `SDF_CMD_READ | SDF_PACKED` and can stream 2-bit event samples.
- Risks:
  - Interrupt sources are level-sensitive and intentionally not re-enabled once triggered, so async users must expect latching/one-shot behavior until reset/cancel.
  - Private async state is manually `kfree()`'d in detach rather than auto-freed through subdevice private helpers.

## `sources/bpf-next/drivers/comedi/drivers/addi_apci_2200.c`
- Purpose: simple APCI-2200 driver with 8 DI, 16 DO, and a watchdog.
- Key symbols: register macros `APCI2200_*`, DI/DO `insn_bits`, `apci2200_reset()`, watchdog initialization through `addi_watchdog_init()`.
- Dependencies: COMEDI PCI and shared watchdog helper.
- Integration role: straightforward `auto_attach` creating 3 subdevices and resetting outputs/watchdog at attach and detach.
- Risks: no IRQ or async support; state model is purely synchronous register reads/writes.

## `sources/bpf-next/drivers/comedi/drivers/addi_apci_3120.c`
- Purpose: complex analog-input-focused driver for APCI-3120/APCI-3001 with DMA-capable async AI, optional AO, small DI/DO, and a timer/counter/watchdog-like timer 2 block.
- Key symbols:
  - Hardware/DMA: `struct apci3120_private`, `struct apci3120_dmabuf`, `apci3120_addon_write()`, `apci3120_init_dma()`, `apci3120_setup_dma()`, `apci3120_interrupt_dma()`.
  - Timing/control: `apci3120_ns_to_timer()`, timer read/write/mode helpers, `apci3120_set_chanlist()`.
  - AI/AO ops: `apci3120_ai_cmdtest()`, `apci3120_ai_cmd()`, `apci3120_ai_insn_read()`, `apci3120_ao_insn_write()`.
- Dependencies: COMEDI PCI core, AMCC S5933 DMA registers, async buffer helpers, DMA-coherent allocations, readback helper for AO.
- Integration role: on IRQ-capable systems, `auto_attach` enables PCI bus mastering, may allocate one or two DMA buffers, and exposes 5 subdevices: AI, optional AO, DI, DO, timer.
- Risks:
  - DMA path has many hardware-specific assumptions: transfer count handling, FIFO advance mode, double-buffer restart policy, and scan-byte alignment.
  - EOS interrupt branch appears to set `devpriv->mode |= APCI3120_MODE_EOS_IRQ_ENA` after servicing, which looks like reasserting rather than clearing; worth checking against hardware docs.
  - Timer 2 is multiplexed across timer/counter/watchdog modes and shares board control fields with DIO bits.

## `sources/bpf-next/drivers/comedi/drivers/addi_apci_3501.c`
- Purpose: APCI-3501 analog output driver with EEPROM-backed channel-count discovery, 2 DI, 2 DO, and a readable internal EEPROM subdevice.
- Key symbols: AO register macros, EEPROM access helpers `apci3501_eeprom_wait()`, `apci3501_eeprom_readw()`, `apci3501_eeprom_get_ao_n_chan()`, AO write path `apci3501_ao_insn_write()`, EEPROM subdevice read `apci3501_eeprom_insn_read()`.
- Dependencies: COMEDI PCI, AMCC S5933 NVRAM register layout, readback support for AO.
- Integration role: `auto_attach` probes BAR0/1, infers whether the board has 4 or 8 AO channels from EEPROM contents, and creates AO, DI, DO, placeholder timer/watchdog, and EEPROM memory subdevices.
- Risks:
  - Comments and control bits around bipolar/unipolar wording are internally inconsistent; code clearly toggles one global range mode for all AO channels.
  - EEPROM parsing is schema-like but lightly validated; if EEPROM contents are unexpected, AO channel count can become 0 and disable the AO subdevice.

## `sources/bpf-next/drivers/comedi/drivers/addi_apci_3xxx.c`
- Purpose: umbrella driver for many ADDI APCI-3000/301x/310x/3500 variants, mostly centered on AI plus optional AO, digital I/O, and TTL I/O, with limited async AI support.
- Key symbols: very large `apci3xxx_boardtypes[]` metadata table, AI range tables, `apci3xxx_ai_setup()`, `apci3xxx_ai_ns_to_timer()`, `apci3xxx_ai_cmdtest()/cmd()`, AO write path, DI/DO/TTL DIO handlers, `apci3xxx_reset()`.
- Dependencies: COMEDI PCI, MMIO BAR mapping, IRQ support for one restricted async AI mode, readback helper for AO.
- Integration role: board metadata drives subdevice composition. `auto_attach` maps BAR2/3, optionally requests IRQ, counts required subdevices dynamically, and instantiates only the features present on that board.
- Risks:
  - The async AI path is intentionally incomplete: comments admit hardware supports more scan modes than implemented, and `len_chanlist` is forced to 1 with IRQ support.
  - `apci3xxx_ai_ns_to_timer()` writes `*ns = timer * time_base`; `time_base` is an enum index, not the chosen unit base, so that normalized value looks suspicious.
  - Reset path calls `disable_irq(dev->irq)` / `enable_irq(dev->irq)` unconditionally; behavior when no IRQ was assigned depends on surrounding kernel semantics.

## `sources/bpf-next/drivers/comedi/drivers/addi_tcw.h`
- Purpose: shared register/bit definitions for ADDI timer/counter/watchdog blocks used by multiple drivers.
- Important symbols: base offsets `ADDI_TCW_VAL_REG`, `RELOAD_REG`, `TIMEBASE_REG`, `CTRL_REG`, `STATUS_REG`, `IRQ_REG`, warning/sync registers; control bits such as `ADDI_TCW_CTRL_CNTR_ENA`, `ADDI_TCW_CTRL_TIMER_ENA`, `ADDI_TCW_CTRL_IRQ_ENA`, `ADDI_TCW_STATUS_OVERFLOW`.
- Dependencies: header-only; consumed by drivers and the shared watchdog module.
- Integration role: establishes a common ABI for board-specific TCW wrappers, enabling generic watchdog code and partially generic timer/counter handlers.
- Study note: some fields are generic supersets, and not every board uses every register/bit.

## `sources/bpf-next/drivers/comedi/drivers/addi_watchdog.c`
- Purpose: shared COMEDI watchdog subdevice implementation for ADDI boards using the common TCW watchdog block.
- Key symbols: `struct addi_watchdog_private`, `addi_watchdog_insn_config()`, `addi_watchdog_insn_read()`, `addi_watchdog_insn_write()`, exported helpers `addi_watchdog_reset()` and `addi_watchdog_init()`.
- Dependencies: COMEDI core, shared TCW register map, and board drivers that provide the watchdog I/O base.
- Integration role: board drivers call `addi_watchdog_init()` on a subdevice instead of duplicating watchdog logic; config uses `INSN_CONFIG_ARM` / `DISARM`, reads status register, and “pings” via writes with `ADDI_TCW_CTRL_TRIG`.
- Risks: timeout units are hard-coded as 20 ms per reload step in a log message; if a board’s watchdog timebase differs, userspace-visible messaging becomes misleading.

## `sources/bpf-next/drivers/comedi/drivers/addi_watchdog.h`
- Purpose: minimal public header for the shared ADDI watchdog helper.
- Important symbols: forward declaration of `struct comedi_subdevice`, prototypes for `addi_watchdog_reset()` and `addi_watchdog_init()`.
- Integration role: included by board drivers that attach watchdog subdevices.
- Study note: all behavior lives in `addi_watchdog.c`; this header is only an interface boundary.

## `sources/bpf-next/drivers/comedi/drivers/adl_pci6208.c`
- Purpose: PCI driver for ADLink PCI-6208/6216 analog-output boards, plus 4 DI and 4 DO.
- Key symbols: AO status/control register macros, `pci6208_ao_eoc()`, `pci6208_ao_insn_write()`, DI/DO `insn_bits`, `pci6208_auto_attach()`.
- Dependencies: COMEDI PCI, `comedi_timeout()` for DAC-ready polling, `comedi_offset_munge()` because hardware expects two’s-complement AO values, readback helper for AO.
- Integration role: always exposes 16 AO channels even though comments note upper 8 are not physically usable on PCI-6208; also exposes small digital I/O subdevices.
- Risks: userspace can address nominal channels that may not exist electrically on PCI-6208 hardware; driver intentionally does not distinguish 6208 vs 6216 at runtime.

## `sources/bpf-next/drivers/comedi/drivers/adl_pci7250.c`
- Purpose: driver for PCI-7250/LPCI-7250/LPCIe-7250 relay output and isolated DI boards, supporting both I/O-port and MMIO register access.
- Key symbols: bus-width abstraction `adl_pci7250_read8()/write8()`, DO/DI `insn_bits`, subsystem-ID-based channel sizing in `pci7250_auto_attach()`.
- Dependencies: COMEDI PCI core; conditional `CONFIG_HAS_IOPORT` support; BAR2 must expose at least 8 bytes.
- Integration role: auto-detects whether board is newer MMIO LPCIe variant or older port-I/O variant, then exposes one DO and one DI subdevice with either 8 or 32 channels depending on subsystem device ID.
- Risks: 32-channel assumption for older boards is deliberate and may exceed actual fitted hardware if optional expansion modules are absent, though comments say it should fail harmlessly.

## `sources/bpf-next/drivers/comedi/drivers/adl_pci7x3x.c`
- Purpose: multi-board isolated digital I/O driver for ADLink PCI-723x/743x family, including limited interrupt-driven DI support for PCI-7230.
- Key symbols: board table `adl_pci7x3x_boards[]`, PLX interrupt control constants, IRQ flow `adl_pci7x3x_interrupt()` and `process_irq()`, async cmd handlers `adl_pci7x3x_asy_cmd*()`, DI/DO handlers.
- Dependencies: COMEDI PCI, PLX9052 local interrupt controller (`plx9052.h`), subdevice-private state via `comedi_alloc_spriv()`.
- Integration role: metadata determines how many DI/DO subdevices to create; PCI-7230 also gets two extra 1-channel IRQ subdevices wired to DI channels 0 and 1.
- Risks:
  - Interrupt support is explicitly incomplete for the wider family; only PCI-7230-style IRQ lines are handled.
  - `s->private` is used both as raw register offsets and as typed subdevice-private structs depending on subdevice kind, so reading call sites carefully matters.
  - `dev->read_subdev` is overwritten for each IRQ subdevice during setup; only the last one is retained globally, though actual IRQ processing indexes subdevices directly.

## `sources/bpf-next/drivers/comedi/drivers/adl_pci8164.c`
- Purpose: very thin register-window driver for the ADLink PCI-8164 motion-control card, exposing four “process” subdevices mirroring per-axis register pairs.
- Key symbols: axis/register macros `PCI8164_AXIS()`, `PCI8164_*_REG`, generic `adl_pci8164_insn_read()/write()`, `adl_pci8164_auto_attach()`.
- Dependencies: COMEDI PCI only; no IRQ, DMA, or helper subsystems.
- Integration role: creates 4 `COMEDI_SUBD_PROC` subdevices, each with 4 channels corresponding to axes, and maps reads/writes directly to per-axis command/status or buffer registers.
- Risks: essentially no policy or validation beyond width/range; this is a raw access wrapper, so semantics depend heavily on userspace knowing the board register model.
