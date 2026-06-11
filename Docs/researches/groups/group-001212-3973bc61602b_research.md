## `sources/bpf-next/drivers/comedi/drivers/pcmuio.c`
Purpose: Comedi ISA/PC-104 DIO driver for Winsystems PCM-UIO48A/96A boards, exposing 24-channel subdevices with per-bit input/output direction and optional edge-trigger IRQ capture on the first 24 lines of each ASIC.

Important symbols/configuration: `pcmuio_board` selects 1 vs 2 ASICs; `pcmuio_private` tracks per-ASIC locks and IRQ state; `pcmuio_write()`/`pcmuio_read()` serialize page-selected register access; `pcmuio_dio_insn_bits()` implements inverted-output semantics; `pcmuio_cmd*()` provide interrupt-driven `COMEDI_SUBD_DIO` command support. Attach uses config options `[0]=iobase`, `[1]=irq1`, `[2]=irq2`.

Dependencies: Linux port I/O (`inb/outb`), IRQ APIs, Comedi core helpers for subdevice allocation, DIO state/config handling, async command validation, and event buffering.

Integration role: Bridges the board’s page-based WS16C48 register model into standard Comedi DIO operations and optional command-driven edge event acquisition. The 96-channel board is modeled as four 24-bit subdevices; IRQ-capable logic is only attached to subdevices 0 and 2.

Risks: Driver comments explicitly say IRQ support is untested. The hardware uses inverted logic for outputs/reads, so state handling is easy to misread. `pcmuio_handle_intr_subdev()` assumes command chanlist mapping is the user-visible bit order, not hardware channel order. Shared IRQ handling across two ASICs is supported but increases race/debug complexity.

Study notes: The main conceptual pieces are page-locked register banking, per-subdevice ASIC/port mapping via `s->index`, and the separation between ordinary DIO instructions and command/interrupt mode.

## `sources/bpf-next/drivers/comedi/drivers/plx9052.h`
Purpose: Register-offset and bitfield header for the PLX 9052 PCI interface chip, intended for reuse by Comedi PCI drivers.

Important symbols/configuration: `PLX9052_INTCSR` defines local interrupt enable/polarity/status bits; `PLX9052_CNTRL` defines user I/O pins, PCI BAR mode, EEPROM interface, reload/reset, and PCI read/write policy bits.

Dependencies: Linux `BIT()` macro; otherwise header-only constants with no runtime code.

Integration role: Centralizes chip register definitions so device drivers can program PLX-local interrupt routing, EEPROM control, and miscellaneous bridge settings without duplicating magic numbers.

Risks: This is purely declarative, so correctness depends on consumers using the exact bit meanings. Any datasheet drift or copy error here would propagate into all PLX9052-based drivers.

Study notes: Useful as a hardware glossary. The two key control surfaces are interrupt routing (`INTCSR`) and board/EEPROM/user-I/O control (`CNTRL`).

## `sources/bpf-next/drivers/comedi/drivers/plx9080.h`
Purpose: Large register/macro header for PLX PCI 9080, including scatter-gather DMA descriptor layout and a helper to abort DMA safely.

Important symbols/configuration: `struct plx_dma_desc` documents hardware DMA descriptor format; register families cover local address spaces, direct master, mailbox/doorbell, interrupts, DMA mode/address/size/descriptor/status, and queue control. `plx9080_abort_dma()` polls `DMACSR`, issues `ABORT`, and waits for `DONE`.

Dependencies: Linux `types.h`, `bitops.h`, `delay.h`, `errno.h`, `io.h`; consumers are expected to use MMIO read/write helpers and these bitfields.

Integration role: ABI/hardware contract layer for PLX9080-based boards such as `rtd520.c`. It standardizes descriptor layout and device register programming in one include.

Risks: Visible macro quality issues exist: `PLX_LBRD_TO_MSIWS()` references `PLS_LBRD_MSIWS_MASK` (typo), and `PLX_DBPBAM_PFLIMIT` is named inconsistently with surrounding `DMPBAM` macros. Consumers depending on those exact names may fail or miscompile. The header is extensive enough that unused bugs can hide for a long time.

Study notes: Focus first on `INTCSR`, DMA registers (`DMAMODE`, `DMAPADR`, `DMALADR`, `DMASIZ`, `DMADPR`, `DMACSR`), and descriptor flags; that is the minimum needed to understand PLX-backed streaming drivers.

## `sources/bpf-next/drivers/comedi/drivers/quatech_daqp_cs.c`
Purpose: PCMCIA Comedi driver for Quatech DAQP-208/308 data acquisition cards, covering AI, AO, DI, and DO, with optional interrupt-driven AI command mode.

Important symbols/configuration: The register block is densely defined at the top. `daqp_private` stores pacer divider and suspend/resume stop flag. `daqp_ai_insn_read()` handles one-shot ADC reads; `daqp_ai_cmdtest()`/`daqp_ai_cmd()` implement timed streaming with a programmed scanlist and FIFO threshold strategy; `daqp_interrupt()` drains the FIFO into Comedi buffers; `daqp_ao_insn_write()` performs direct-update DAC writes.

Dependencies: Comedi PCMCIA helpers (`comedi_pcmcia_enable`, `comedi_pcmcia_auto_config`), PCMCIA IRQ lifecycle, core Comedi timing/trigger helpers, and port I/O.

Integration role: Maps the DAQP card into four subdevices and uses the card FIFO plus IRQs to support buffered AI acquisition when an IRQ is assigned. Suspend/resume gates all I/O through `devpriv->stop`.

Risks: Triggering capabilities are intentionally incomplete; comments list unsupported external/timed DAC modes and other omissions. FIFO threshold behavior is deliberately approximate and may overshoot requested samples by a small amount. `daqp_clear_events()` depends on repeated status reads to clear sticky bits, which suggests hardware fragility. AO timing is slow enough that userspace write bursts may block on `comedi_timeout()`.

Study notes: The scanlist programming format and FIFO-threshold algorithm are the core ideas. This is also a good example of a Comedi PCMCIA driver using both instruction mode and async command mode.

## `sources/bpf-next/drivers/comedi/drivers/rtd520.c`
Purpose: PCI/PC104+ Comedi driver for RTD DM7520/PCI4520 multifunction boards with AI, AO, DIO, counters, interrupts, and MMIO-based operation.

Important symbols/configuration: Huge board-local register map (`LAS0_*`, `LAS1_*`); `rtd_boardinfo` selects range tables; `rtd_private` tracks MMIO regions, transfer counts, FIFO size, and timer source shadow state. `rtd_load_channelgain_list()` programs CGT/CGL hardware; `rtd520_probe_fifo_depth()` detects 1K vs 8K FIFO; `rtd_ai_cmdtest()`/`rtd_ai_cmd()` configure paced scans; `rtd_interrupt()` empties FIFO based on half-full/about-counter logic; `rtd_counter_insn_config()` wires 8254 source selection.

Dependencies: Comedi PCI and 8254 helpers, MMIO accessors, PCI config space, IRQ APIs, and `plx9080.h` for PLX bridge interrupt bits.

Integration role: Exposes four subdevices: AI, AO, DIO, and 8254 counters. The driver sets up the PLX bridge, maps three BARs, probes ADC FIFO depth at runtime, and uses board timers/about-counter interrupts to stream AI data into Comedi buffers.

Risks: File comments say “Not SMP safe” and DMA usage appears historically problematic, but visible code mostly uses programmed-I/O/interrupt paths. There is a visible mismatch risk: `DMA_MODE_BITS`/`DMA_TRANSFER_BITS` reference PLX macro names not present in the provided `plx9080.h`, suggesting stale or incomplete DMA code in this snapshot. Trigger comments note assumptions/bugs around `TRIG_NOW` start behavior and queued interrupts. Board timing logic is subtle and easy to misuse.

Study notes: Read in this order: range encoding via `rtd_convert_chan_gain()`, FIFO probe, instruction-mode AI/AO, then async AI command setup. The driver is a good example of a memory-mapped Comedi PCI device with board-specific pacing and interrupt batching.

## `sources/bpf-next/drivers/comedi/drivers/rti800.c`
Purpose: Legacy ISA Comedi driver for Analog Devices RTI-800/815 boards, supporting AI, optional AO, DI, and DO in instruction mode.

Important symbols/configuration: Config options select AI mux mode, AI range, AI/AO binary encoding, and AO per-channel ranges. `rti800_private` caches ADC/DAC coding modes and the last `MUXGAIN` image. `rti800_ai_insn_read()` programs channel/gain, inserts gain-dependent settling delays, triggers conversion, and munges two’s-complement data when configured. `rti800_ao_insn_write()` handles per-channel encoding. Digital output is inverted in hardware.

Dependencies: Comedi legacy attach flow, I/O region request, port I/O, and `comedi_timeout()` polling.

Integration role: Creates up to four subdevices and uses options to reflect board wiring/encoding instead of probing hardware. RTI-815 gets AO; RTI-800 marks that subdevice unused.

Risks: IRQ option exists in comments but is unused. Timing depends on heuristic `udelay()` values after MUXGAIN changes. AI range table and channel count are driven entirely by module configuration, so a wrong setup silently changes interpretation of samples.

Study notes: The key pattern is “static ISA board with user-supplied analog encoding/range metadata.” `muxgain_bits` caching avoids unnecessary hardware writes and is central to correct settling behavior.

## `sources/bpf-next/drivers/comedi/drivers/rti802.c`
Purpose: Minimal ISA Comedi AO driver for Analog Devices RTI-802, exposing eight DAC channels with per-channel coding/range selected from module options.

Important symbols/configuration: `rti802_private` stores per-channel DAC coding (`dac_2comp` vs `dac_straight`) and range tables. `rti802_ao_insn_write()` selects the target DAC, optionally converts offset-binary to two’s complement, writes low/high bytes, and updates software readback.

Dependencies: Comedi legacy attach helpers, simple I/O region request, and port I/O.

Integration role: Single AO subdevice driver; the options array defines range/coding for each DAC independently, which Comedi exposes through `range_table_list`.

Risks: Entire behavior depends on correct user configuration of 16 option slots. No readback from hardware exists beyond cached software state. There is no validation beyond choosing bipolar/unipolar and coding mode.

Study notes: This file is intentionally small; the most relevant detail is how `range_table_list` is built dynamically per channel, unlike single-range AO drivers.

## `sources/bpf-next/drivers/comedi/drivers/s526.c`
Purpose: ISA Comedi driver for Sensoray 526, providing GPCT/counter, AI, AO, and grouped DIO support in instruction mode.

Important symbols/configuration: Extensive register/macro map for timers, watchdog, analog I/O, DIO, interrupts, EEPROM, and GPCT mode/control. `s526_private` stores per-counter application config and cached AI control word. `s526_gpct_insn_config()` supports quadrature encoder, single-pulse, and pulse-train modes by programming preload/mode/control registers; `s526_ai_insn_read()` uses interrupt-status polling for conversion completion; `s526_ao_insn_write()` waits for AO completion; `s526_dio_insn_config()` enforces 4-bit group direction.

Dependencies: Comedi legacy attach flow, port I/O, and generic timeout polling.

Integration role: Exposes four subdevices and translates high-level Comedi GPCT config instructions into Sensoray-specific register programming. AI and AO both rely on the shared interrupt-status register as a polled EOC source.

Risks: Visible macro defects are significant. `S526_TIMER_MODE` references `x` without taking a parameter, and `S526_GPCT_CTRL_EV_STATUS_MASK` uses `S526_GPCT_EV_STATUS` which is not defined in the visible file. These are compile-time correctness red flags. Some GPCT config paths contain dead/duplicated code under `#if 1/#else`, suggesting historical churn. No command-mode acquisition exists.

Study notes: Separate “macro quality” from “runtime logic” when reading this file. The counter setup API is the most domain-specific part; DIO grouping and AI/AO polling are comparatively straightforward.

## `sources/bpf-next/drivers/comedi/drivers/s626.c`
Purpose: Complex PCI Comedi driver for Sensoray 626, covering AI command streaming via RPS/DMA, AO via serialized DAC transfers, 48 DIO lines, and 6 encoder/counter channels.

Important symbols/configuration: `s626_private` holds AI command state, counter interrupt masks, DMA buffers, DAC polarity/image state, and EEPROM/I2C address. Core subsystems are DEBI access (`s626_debi_*()`), I2C EEPROM (`s626_i2c_*()`), DAC streaming (`s626_send_dac()`, `s626_set_dac()`, trim DAC helpers), counter configuration (`s626_set_mode*()`, `s626_set_int_src()`, `s626_timer_load()`), DIO IRQ routing, ADC RPS program builder (`s626_reset_adc()`), and the AI command state machine (`s626_ai_cmd*()`, `s626_irq_handler()`).

Dependencies: Comedi PCI framework, coherent DMA allocation, SAA7146-style MMIO register model, shared IRQs, and the companion hardware header `s626.h`.

Integration role: This is a full-stack hardware driver. It initializes the SAA7146 bridge, audio/DEBI/I2C interfaces, DMA buffers, trim DAC calibration, counters, DIO banks, and then exposes six subdevices. AI command mode is built around a custom RPS program and interrupt-driven end-of-scan handling.

Risks: Highest complexity in this group. The driver mixes multiple asynchronous mechanisms: DMA, RPS scripting, DIO edge IRQs, counter overflow IRQs, and manual MMIO/DEBI sequencing. Comments describe hardware workarounds and sequencing sensitivities, especially around DAC writes and first RPS DEBI writes. `s626_enc_insn_config()` explicitly notes misuse of `data[0]` versus normal `INSN_CONFIG_*` semantics. `s626_allocate_dma_buffers()` can leak the first coherent buffer if the second allocation fails.

Study notes: Treat it as several mini-drivers sharing one PCI device. Read `s626.h` alongside it. For AI, focus on poll-list encoding, RPS program construction, and how external/timer triggers are converted into DIO/counter events that kick the RPS engine.

## `sources/bpf-next/drivers/comedi/drivers/s626.h`
Purpose: Hardware definition header for Sensoray 626, including DMA layout, PCI/gate-array register offsets, RPS opcodes, DEBI/I2C constants, DIO register maps, and a large counter-mode bitfield framework.

Important symbols/configuration: DMA sizes and buffer layout (`S626_DMABUF_SIZE`, `S626_ADC_DMABUF_DWORDS`, `S626_DAC_WDMABUF_OS`); interrupt bits (`S626_IRQ_*`); RPS instructions and signals; SAA7146 register offsets (`S626_P_*`); gate-array local-bus offsets (`S626_LP_*`); audio/DAC timeslot constants; DEBI/I2C helpers; standardized counter setup/get/set macros for CRA/CRB and abstract “setup” values.

Dependencies: Header-only macro layer; consumed heavily by `s626.c`.

Integration role: This file is effectively the low-level ABI for the Sensoray 626 driver. It abstracts raw bit positions into reusable builders/parsers so the C file can manipulate counters, DIO capture, ADC gain/channel selection, and SAA7146 RPS/audio control with symbolic names.

Risks: The macro surface is large and dense; wrong masks or overlapping semantics are hard to audit. Some comments show dual use of the same register bits for read vs write meaning, which is easy to misuse. Many generated masks/macros assume callers understand whether fields belong to counter A or B halves.

Study notes: Best read as three sections: SAA7146/MMIO control, local gate-array registers, and counter bitfield machinery. The standardized setup macros are the key to decoding counter configuration in `s626.c`.

## `sources/bpf-next/drivers/comedi/drivers/ssv_dnp.c`
Purpose: Very small Comedi DIO driver for SSV DIL/Net-PC embedded systems, using chipset setup/data registers rather than a dedicated DAQ device.

Important symbols/configuration: `CSCIR`/`CSCDR` are the index/data ports; `PAMR/PBMR/PCMR` are mode registers; `PADR/PBDR/PCDR` are data registers. `dnp_dio_insn_bits()` handles the port-C bit remapping; `dnp_dio_insn_config()` updates mode bits per channel; attach/detach force all ports back to input mode.

Dependencies: Comedi core and raw port I/O only. No resource allocation is needed because the ports are assumed permanently reserved by platform hardware.

Integration role: Exposes a single 20-channel DIO subdevice. Port A and B map directly; port C uses only high nibble data bits, with mode bits interleaved in a nontrivial way.

Risks: Port C encoding is easy to misunderstand; comments explain that only certain PCMR bits must be touched and that data bits 0..3 correspond to PCDR bits 4..7. Because the driver does not request I/O ports, it relies on platform conventions remaining true.

Study notes: This is a good example of adapting awkward embedded GPIO register layouts into Comedi’s generic `insn_bits`/`insn_config` model.

## `sources/bpf-next/drivers/comedi/drivers/tests/Makefile`
Purpose: Kbuild fragment for Comedi driver unit tests.

Important symbols/configuration: `ccflags-$(CONFIG_COMEDI_DEBUG) := -DDEBUG` enables debug builds globally for this test directory. `obj-$(CONFIG_COMEDI_TESTS_EXAMPLE)` and `obj-$(CONFIG_COMEDI_TESTS_NI_ROUTES)` gate which test modules are built. `CFLAGS_ni_routes_test.o := -DDEBUG` forces debug for that one object regardless of directory-wide flags.

Dependencies: Linux kbuild configuration symbols and per-object CFLAGS support.

Integration role: Hooks the test sources into the kernel build when the relevant `CONFIG_COMEDI_TESTS_*` options are enabled.

Risks: Very small file; main risk is configuration skew if a test expects `DEBUG` but its config option does not imply it.

Study notes: This is standard kernel test-module plumbing, not runtime driver logic.

## `sources/bpf-next/drivers/comedi/drivers/tests/comedi_example_test.c`
Purpose: Minimal example kernel unit test module for Comedi test infrastructure, using fake board/device data rather than real driver code.

Important symbols/configuration: A dummy `struct comedi_device` is declared locally with only `board_name` and `item`. `init_fake()` seeds state. `test0()` demonstrates positive and negative assertions through `unittest()`. Module init registers the `unit_tests` array with `exec_unittests("example", ...)`.

Dependencies: `unittest.h` test harness, module init/exit infrastructure, and kernel module build environment.

Integration role: Serves as documentation-by-example for how to structure small Comedi unit-test modules and invoke the common harness.

Risks: The fake `struct comedi_device` intentionally diverges from the real Comedi struct, so this file is only useful as a harness example, not as realistic behavioral coverage.

Study notes: The important pattern is the static test function array and the `exec_unittests()` entrypoint; everything else is scaffolding.
