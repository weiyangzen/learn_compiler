## `sources/bpf-next/drivers/comedi/drivers/cb_pcidas64.c`
- Purpose: large Comedi PCI driver for Measurement Computing PCI-DAS 64xx/60xx/4020 families using a PLX9080 bridge; supports AI, AO, DIO/8255, calibration devices, EEPROM access, DMA-backed streaming, and board-specific timing/trigger behavior.
- Important symbols/configuration: extensive register/bitfield enums define three hardware layouts (`LAYOUT_60XX`, `LAYOUT_64XX`, `LAYOUT_4020`); `pcidas64_board` and `pcidas64_boards[]` encode per-board channel counts, ranges, FIFO geometry, AO capability, and layout. `pcidas64_private` caches register shadows, DMA rings, I2C/calibration state, and pacing state.
- Dependencies: Comedi PCI core, `comedi_8255`, PLX 9080 helpers from `plx9080.h`, Linux DMA/IRQ primitives. AI/AO command logic depends on Comedi async buffers/events and command validation helpers.
- Integration role: this is a feature-rich hardware backend. `auto_attach()` maps BARs, computes PLX local addresses, allocates coherent DMA buffers/descriptors, initializes PLX/STC state, requests IRQ, and builds 10 subdevices. Interrupt path splits AI/AO handling and bridges PLX DMA completion into Comedi buffer/event flow.
- Risks: very stateful and timing-sensitive. Multiple comments acknowledge hardware quirks and incomplete behavior: disabled hardware sample counter due to race, unsupported simultaneous AO plus external AI queue, slow bit-banged I2C with fake ACK handling, board-specific undocumented bits, and TODOs around external queue/AO conflicts. Register shadow correctness is critical because many writes are read-modify-write on cached fields under spinlock.
- Study notes: trace control through `ai_cmdtest()`/`ai_cmd()`/`handle_ai_interrupt()` and `ao_cmdtest()`/`ao_cmd()`/`handle_ao_interrupt()`. The key abstractions are queue selection (`use_internal_queue_6xxx()`), pacing setup (`check_adc_timing()`, `set_ai_pacing()`), DMA descriptor rings, and calibration paths (`caldac_write()`, `ad8402_write()`, `read_eeprom()`).

## `sources/bpf-next/drivers/comedi/drivers/cb_pcidda.c`
- Purpose: PCI-DDA series analog-output-focused Comedi PCI driver with two 8255 DIO blocks and EEPROM-driven per-range calibration.
- Important symbols/configuration: `cb_pcidda_board`/`cb_pcidda_boards[]` choose AO channel count and resolution; `cb_pcidda_ranges` exposes six AO ranges. Serial control registers `DACALIBRATION1/2` drive EEPROM and caldacs through software bit-banging.
- Dependencies: Comedi PCI core, `comedi_8255`. Uses port I/O only; no interrupts or DMA.
- Integration role: `cb_pcidda_auto_attach()` enables PCI, allocates 3 subdevices, initializes AO and two 8255s, bulk-reads the 128-word EEPROM into `eeprom_data[]`, and primes channel calibration. AO writes call `cb_pcidda_calibrate()` when the requested range changes.
- Risks: only simple AO writes are supported; no buffered/commanded AO. Calibration indexing is opaque and entirely EEPROM-layout-dependent (`index = 2 * range + 12 * channel`). Serial routines have no explicit error handling, locking, or timing validation beyond ordered `outw_p()` sequences.
- Study notes: the calibration story is the main logic. Follow `cb_pcidda_read_eeprom()`, `cb_pcidda_calibrate()`, and `cb_pcidda_ao_insn_write()` together; the AO path is small but depends on cached `ao_range[]` to avoid unnecessary recalibration.

## `sources/bpf-next/drivers/comedi/drivers/cb_pcimdas.c`
- Purpose: Comedi driver for PCIM-DAS1602/16 and PCIe-DAS1602/16, limited to simple AI, AO, DIO, and an exposed 8254 counter/pacer subdevice.
- Important symbols/configuration: BAR2/BAR3/BAR4 register maps encode AI trigger, mux, pacer, burst, gain, and main-connector DIO. `cb_pcimdas_pacer_clk()`, `cb_pcimdas_is_ai_se()`, and `cb_pcimdas_is_ai_uni()` derive runtime configuration from board status bits and jumpers/switches.
- Dependencies: Comedi PCI core, `comedi_8255`, `comedi_8254`, and PLX9052 definitions. Uses I/O-mapped 8254 allocation via `comedi_8254_io_alloc()`.
- Integration role: `auto_attach()` enables PCI, binds hardware-dependent AI range/channel layout, exposes AO with readback, adds one 8255 DIO subdevice plus separate 4-bit DI/DO on the main connector, and wraps the on-board 8254 as a counter subdevice while marking counters 1 and 2 busy for pacer use.
- Risks: driver comments explicitly call it experimental and lacking interrupts, multichannel AI, and FIFO AI despite apparent hardware support. AI read path assumes single-channel polled conversions and reprograms mux/range each call. AO range is jumper-set and not software-readable, so the range table is descriptive rather than enforced.
- Study notes: read `cb_pcimdas_ai_insn_read()` for the current supported acquisition model and `cb_pcimdas_counter_insn_config()` for how board-specific clock-source control is layered on top of generic 8254 support.

## `sources/bpf-next/drivers/comedi/drivers/cb_pcimdda.c`
- Purpose: dedicated driver for the PCIM-DDA06-16 AO board with 6 AO channels and one 8255 DIO block.
- Important symbols/configuration: only two register concepts matter here: per-channel AO registers `PCIMDDA_DA_CHAN(x)` and the 8255 base. The driver assumes the hardware jumper is at the factory default bipolar 5 V output range.
- Dependencies: Comedi PCI core and `comedi_8255`.
- Integration role: `auto_attach()` maps BAR3, creates an AO subdevice with readback and a DIO subdevice via `subdev_8255_io_init()`. `cb_pcimdda_ao_insn_read()` is unusual: it performs an I/O read to trigger simultaneous transfer mode, then returns cached readback data.
- Risks: range and update mode are hardware-jumper controlled and invisible to software, so the exported range table may be wrong for a given board setup. No command support. Simultaneous transfer behavior is only indirectly exposed through AO read, which is easy to miss at the API level.
- Study notes: this file is intentionally narrow. The key design detail is the read-triggered simultaneous AO transfer mode described in the header and implemented in `cb_pcimdda_ao_insn_read()`.

## `sources/bpf-next/drivers/comedi/drivers/comedi_8254.c`
- Purpose: generic reusable 8254 timer/counter support for both PIO and MMIO hardware, including raw counter access, pacer divisor calculations, and subdevice wrapping.
- Important symbols/configuration: transport is abstracted by `comedi_8254_iocb_fn` callbacks chosen by `comedi_8254_io_alloc()` or `comedi_8254_mm_alloc()`. Core exported APIs are `comedi_8254_{read,write,set_mode,load,status}`, pacer helpers, divisor calculators, and `comedi_8254_subdevice_init()`.
- Dependencies: Comedi core, `comedi_8254.h`, Linux I/O helpers, optional `CONFIG_HAS_IOPORT`.
- Integration role: this is infrastructure used by board drivers. It owns oscillator/divisor state, exposes a standard counter subdevice interface, and supports driver-specific extension via `i8254->insn_config`.
- Risks: divisor math can be subtle, especially `comedi_8254_cascade_ns_to_timer()` which searches divisor pairs and must avoid overflow. Busy flags are purely software-enforced; misuse by parent drivers can expose pacer counters accidentally.
- Study notes: the clean split is between low-level register transport (`iocb`) and high-level timer semantics. For consumers, the important entry points are allocation, `comedi_8254_subdevice_init()`, and optional custom `insn_config`.

## `sources/bpf-next/drivers/comedi/drivers/comedi_8255.c`
- Purpose: generic 8255 PPI digital I/O support, exposing an 8255 as a single 24-channel Comedi DIO subdevice.
- Important symbols/configuration: `subdev_8255_private` stores an opaque `context` plus an `io` callback. Initialization helpers are `subdev_8255_io_init()`, `subdev_8255_mm_init()`, and `subdev_8255_cb_init()`. Direction is configured in four hardware blocks via `subdev_8255_insn_config()`.
- Dependencies: Comedi core and `comedi_8255.h`; optional port-I/O support under `CONFIG_HAS_IOPORT`.
- Integration role: foundational helper consumed by many device drivers in this manifest. It centralizes bitfield reads/writes, port grouping semantics, and control word generation.
- Risks: only mode 0 semantics are modeled. Direction is block-granular, so per-channel requests are rounded to the relevant 8-bit or 4-bit group. The callback API pushes all bus/register correctness to the parent driver.
- Study notes: `subdev_8255_do_config()` is the key translation from Comedi `io_bits` to 8255 control word. This file is small but important because many drivers rely on it instead of duplicating DIO logic.

## `sources/bpf-next/drivers/comedi/drivers/comedi_bond.c`
- Purpose: synthetic driver that bonds multiple existing Comedi DIO subdevices from multiple minors into one larger virtual DIO subdevice.
- Important symbols/configuration: `bonded_device` captures opened device/minor/subdevice/channel count; `comedi_bond_private` owns the dynamic array and total channel count. Device selection comes from manual attach config options listing minors.
- Dependencies: Comedi userspace-facing open/close/query helpers from `comedilib`/`comedidev`, dynamic memory, bitmap utilities.
- Integration role: not hardware-facing; it is an aggregation layer. `do_dev_config()` opens each listed `/dev/comediN`, finds all `COMEDI_SUBD_DIO` subdevices, appends them in order, and `bonding_dio_insn_bits()`/`bonding_dio_insn_config()` translate bonded channel ranges back into underlying device operations.
- Risks: DIO-only, no command support, and manual attach only. Error handling during partial bonding is complex because it opens external devices and reallocates the device list incrementally. The `data[1]` packing logic only supports up to 32 channels per bitfield transaction from a given base channel.
- Study notes: the interesting part is channel remapping across heterogeneous subdevices. Read `bonding_dio_insn_bits()` for the range-splitting logic and `bonding_detach()` for minor deduplication during close.

## `sources/bpf-next/drivers/comedi/drivers/comedi_isadma.c`
- Purpose: generic ISA DMA support utilities for Comedi drivers, including channel programming, disable/poll helpers, and coherent buffer allocation for one or two DMA descriptors.
- Important symbols/configuration: exported helpers include `comedi_isadma_program()`, `comedi_isadma_disable()`, `comedi_isadma_disable_on_sample()`, `comedi_isadma_poll()`, `comedi_isadma_set_mode()`, `comedi_isadma_alloc()`, and `comedi_isadma_free()`.
- Dependencies: ISA DMA kernel API (`isa-dma.h`), coherent DMA allocation, Comedi device metadata.
- Integration role: infrastructure for legacy ISA drivers. `comedi_isadma_alloc()` requests DMA channels, sets a 24-bit DMA mask when needed, allocates coherent buffers, and initializes transfer direction in descriptor metadata.
- Risks: ISA DMA is fragile and hardware-specific. `comedi_isadma_disable_on_sample()` relies on short polling loops to avoid stopping on a partial sample and may still stall. Allocation failure path is nontrivial but intentionally funnels through `comedi_isadma_free()`.
- Study notes: the code is utility-grade. Focus on descriptor lifecycle and on why `comedi_isadma_poll()` double-reads residue to handle rollover/bridge quirks.

## `sources/bpf-next/drivers/comedi/drivers/comedi_parport.c`
- Purpose: legacy manual-attach Comedi driver for a standard PC parallel port, exposing data/status/control registers as DIO/DI/DO subdevices and optional IRQ-driven trigger events.
- Important symbols/configuration: base I/O and optional IRQ are attach options. Register handling is split across `PARPORT_DATA_REG`, `PARPORT_STATUS_REG`, and `PARPORT_CTRL_REG`; IRQ mode uses a fourth pseudo-DI subdevice with `SDF_CMD_READ`.
- Dependencies: Comedi core, Linux port I/O and IRQ APIs.
- Integration role: simple software wrapper around a standard printer port. `parport_attach()` requests a 3-byte region, optionally grabs an IRQ, allocates 3 or 4 subdevices, and initializes port state to zero.
- Risks: interrupt subdevice does not report actual pin state; it just writes a zero sample to wake readers on pin-10 interrupts. Direction switching for the data register depends on bidirectional mode support via `PARPORT_CTRL_BIDIR_ENA`. No filtering/debouncing.
- Study notes: useful as an example of a small command-capable DI driver. `parport_intr_cmdtest()` shows minimal Comedi trigger validation for external-trigger wakeups.

## `sources/bpf-next/drivers/comedi/drivers/comedi_test.c`
- Purpose: synthetic Comedi driver that generates deterministic waveform AI data, loopback AO behavior, and modeled DIO wiring; supports both manual attach and auto-configured virtual-device mode.
- Important symbols/configuration: module params `noauto`, `amplitude`, `period` control auto-mode. `waveform_private` holds AI/AO timers, waveform timing, command pacing, and AO loopback state. Waveforms are implemented by `fake_sawtooth()`, `fake_squarewave()`, and `fake_flatline()`.
- Dependencies: Comedi core, kernel timers, ktime/jiffies, class/device registration for auto-created device node.
- Integration role: test backend rather than hardware driver. It exercises Comedi command paths, timing constraint reporting, async buffers, `inttrig`, and DIO config semantics without external hardware.
- Risks: timer-based scheduling is microsecond-rounded and explicitly not RT-priority capable. AO command processing can drop intermediate scans intentionally to keep up. AI/AO “hardware” is purely modeled, so it is good for API/path testing but not for validating electrical assumptions.
- Study notes: this file is valuable for understanding Comedi command implementations. Follow `waveform_ai_cmdtest()`/`waveform_ai_cmd()`/`waveform_ai_timer()` and the analogous AO trio; the DIO model is also intentionally nontrivial, simulating open-collector wiring between paired channels.

## `sources/bpf-next/drivers/comedi/drivers/contec_pci_dio.c`
- Purpose: minimal PCI auto-configured driver for the Contec PIO1616L digital I/O board.
- Important symbols/configuration: only two registers, `PIO1616L_DI_REG` and `PIO1616L_DO_REG`. Two subdevices are exposed: 16-bit DI and 16-bit DO.
- Dependencies: Comedi PCI core only.
- Integration role: straightforward hardware binding. `auto_attach()` enables the PCI device, uses BAR0 as `iobase`, and allocates two simple bitfield-based subdevices.
- Risks: no direction control, interrupts, or command support; behavior is only as rich as the two fixed ports permit.
- Study notes: a compact example of a pure immediate-mode digital PCI driver.

## `sources/bpf-next/drivers/comedi/drivers/dac02.c`
- Purpose: legacy manual-attach driver for DAC-02-compatible 2-channel AO boards.
- Important symbols/configuration: attach option is just I/O base. `das02_ao_ranges` documents jumper-selected ranges; register map is `DAC02_AO_LSB/MSB`. AO is 12-bit with double-buffered write semantics.
- Dependencies: Comedi core and port I/O.
- Integration role: one AO subdevice only. `dac02_ao_insn_write()` performs range-dependent value encoding, including complementary offset-binary inversion for bipolar outputs, then writes LSB and MSB in latch order.
- Risks: actual output range is connector-jumper selected, not software-detectable. No reads from hardware, no command support, and no validation beyond Comedi range metadata.
- Study notes: the main subtlety is the bipolar encoding transformation before splitting the 12-bit sample into nibble/byte writes.

## `sources/bpf-next/drivers/comedi/drivers/daqboard2000.c`
- Purpose: PCI driver for IOtech DAQBoard/2000 family, including FPGA firmware loading, simple AI/AO, and 8255-based DIO.
- Important symbols/configuration: huge MMIO register map for acquisition, DAC, trigger, DIO, timers, DMA, and CPLD/firmware programming. `db2k_boardtypes[]` distinguishes AO channel count. Firmware filename is fixed as `daqboard2000_firmware.bin`.
- Dependencies: Comedi PCI core, `comedi_8255`, PLX9080 register definitions, firmware loader (`comedi_load_firmware()`), MMIO/PLX reset logic.
- Integration role: `db2k_auto_attach()` enables PCI, maps PLX and board MMIO BARs, allocates subdevices, loads FPGA firmware into the CPLD/FPGA path, initializes ADC/DAC state, and exposes AI/AO plus a callback-backed 8255 subdevice.
- Risks: heavily reverse-engineered and incomplete. Comments admit many capabilities are not understood; DMA stop, timer/counter init, and DAC disarm helpers are placeholders. AI implementation is conservative single-conversion logic with repeated scan-list programming. Firmware load path is complex and essential; without firmware the device is nonfunctional.
- Study notes: separate the file into two concerns: FPGA bring-up (`db2k_load_firmware()` and helpers) and the limited runtime data path (`db2k_ai_insn_read()`, `db2k_ao_insn_write()`). The register comments are a major part of the usable documentation here.
