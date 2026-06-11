## `sources/bpf-next/drivers/comedi/drivers/das08.c`
- Purpose and integration: shared Comedi core for DAS08-family boards across ISA/PCI/PCMCIA; `das08_common_attach()` builds up to 6 subdevices (AI, AO, DI, DO, 8255, 8254) from `struct das08_board_struct`.
- Important symbols/configuration: register map macros for AI/status/control/AO; per-board AI range tables and gainlists; `das08_ai_insn_read()` handles three wire encodings (`das08_encode12`, `das08_pcm_encode12`, `das08_encode16`) and shares the control register between AI mux and digital outputs via `devpriv->do_mux_bits`.
- Risks and study notes: no command/streaming AI path here, only insn-style I/O; 16-bit JR decoding relies on a documented but uncertain sign-magnitude assumption; DO and AI mux share one register, so the spinlock around control writes is central to correctness.

## `sources/bpf-next/drivers/comedi/drivers/das08.h`
- Purpose and integration: common contract for all DAS08 front-ends; defines board capability metadata, private driver state, and the exported `das08_common_attach()` entry point.
- Important symbols/configuration: `enum das08_ai_encoding` and `enum das08_lrange` drive data decoding and range-table selection; `struct das08_board_struct` captures per-board channel counts, offsets, encoding, and I/O size; `struct das08_private_struct` stores shared control-register bits and optional programmable-gain lookup.
- Risks and study notes: front-end drivers must set `dev->board_ptr` and allocate `dev->private` before calling the common attach path; the abstraction is intentionally narrow and hardware-specific.

## `sources/bpf-next/drivers/comedi/drivers/das08_cs.c`
- Purpose and integration: PCMCIA wrapper for a single DAS08-compatible card, `pcm-das08`, delegating all functional setup to `das08_common_attach()`.
- Important symbols/configuration: `das08_cs_boards[]` fixes 12-bit AI, `das08_pcm_encode12`, 3 DI/3 DO, and 16 I/O bytes; `das08_cs_auto_attach()` uses `comedi_pcmcia_enable()`, then sets `dev->board_ptr` and allocates `das08_private_struct`.
- Risks and study notes: single-board hardcoding means there is no per-card probe differentiation; command support is explicitly absent, so this is basic insn-driven support only.

## `sources/bpf-next/drivers/comedi/drivers/das08_isa.c`
- Purpose and integration: ISA/PC-104 transport layer for many DAS08 variants, all funneled into the common DAS08 core.
- Important symbols/configuration: `das08_isa_boards[]` is the real hardware matrix, encoding JR vs non-JR, AI/AO widths, programmable-gain flavor, optional 8255/8254 offsets, and I/O footprint; `das08_isa_attach()` allocates private state, reserves the I/O region, then calls `das08_common_attach()`.
- Risks and study notes: several `iosize` comments are marked “unchecked”; correct board selection matters because range tables, AI encoding, and subdevice layout are all table-driven.

## `sources/bpf-next/drivers/comedi/drivers/das08_pci.c`
- Purpose and integration: PCI-specific front-end for `pci-das08`, again using the shared DAS08 implementation.
- Important symbols/configuration: one board descriptor with 12-bit AI, bipolar-5 range table selection, 3 DI/4 DO, and 8254 at offset 4; `das08_pci_auto_attach()` enables PCI, uses BAR 2 (`pci_resource_start(pdev, 2)`), and then calls `das08_common_attach()`.
- Risks and study notes: probe logic is minimal because only one board is supported; BAR selection is fixed in code and must match the board layout.

## `sources/bpf-next/drivers/comedi/drivers/das16.c`
- Purpose and integration: large ISA DAS16-family driver covering many Keithley/ComputerBoards models with insn I/O plus DMA-backed AI commands.
- Important symbols/configuration: big board table captures maxdata, speed, gain family, AO/8255 presence, I/O span, and ID nibble; async AI path combines 8254 pacing, ISA DMA, and a software timer (`das16_timer_interrupt()`) that polls DMA progress; attach logic also supports user-defined AI/AO ranges when boards lack programmable gain.
- Risks and study notes: command validation requires consecutive channels with identical gain; DMA only uses ISA channels 1 or 3; `option[1]` IRQ is effectively obsolete here, while odd 16-byte base placements can disable the 8255 subdevice.

## `sources/bpf-next/drivers/comedi/drivers/das16m1.c`
- Purpose and integration: dedicated CIO-DAS16/M1 driver with FIFO-based AI, IRQ/poll command support, DI/DO, and a secondary 8255 subdevice.
- Important symbols/configuration: queue RAM (`DAS16M1_Q_ADDR_REG`/`DAS16M1_Q_REG`) stores channel/range sequences; one 8254 provides pacing, another counter infers FIFO fill level in `das16m1_handler()`; `das16m1_ai_munge()` strips the lower 4 channel-ID bits from FIFO samples.
- Risks and study notes: hardware imposes unusual chanlist rules, enforced by `das16m1_ai_check_chanlist()`; overflow detection is best-effort only; attach accepts several IRQ values, but `das16m1_irq_bits()` only maps a subset, so some “valid” IRQs program selector value 0.

## `sources/bpf-next/drivers/comedi/drivers/das1800.c`
- Purpose and integration: DAS-1700/DAS-1800 family ISA driver with rich AI command support, optional DMA, optional AO, and digital I/O.
- Important symbols/configuration: indirect addressing through `DAS1800_SELECT` gates access to ADC/QRAM/DAC and is protected by `dev->spinlock`; QRAM stores chanlists, `das1800_ai_cmdtest()` splits paced vs burst timing rules, and DMA/fifo/polled draining all converge in `das1800_ai_handler()`.
- Risks and study notes: unipolar and bipolar ranges cannot be mixed in one chanlist; waveform AO boards are detected but intentionally unsupported; unspecified-board probing falls back to a representative board and warns, so explicit board naming is safer.

## `sources/bpf-next/drivers/comedi/drivers/das6402.c`
- Purpose and integration: DAS6402-12/16 ISA driver with AI, AO, DI, DO, and optional interrupt-driven paced AI commands.
- Important symbols/configuration: enhanced-mode register model, 10 MHz 8254 pacer, AI mode synthesis from chanspec in `das6402_ai_set_mode()`, and per-channel AO range bookkeeping in `devpriv->ao_range`; `das6402_reset()` establishes default ADC/DAC/digital state.
- Risks and study notes: `das6402_ai_insn_read()` breaks on timeout but still returns `insn->n`; 16-bit AO writes use `DAS6402_AO_LSB_REG(chan)` for both bytes instead of LSB/MSB registers; reset appears to zero DAC0 twice rather than both channels.

## `sources/bpf-next/drivers/comedi/drivers/das800.c`
- Purpose and integration: DAS-800/801/802 family driver with insn AI/DI/DO and optional IRQ-driven AI command support.
- Important symbols/configuration: hidden register access goes through `das800_ind_write()`/`das800_ind_read()` by retargeting base+2/base+7; command setup programs scan limits, gain, external/internal conversion mode, and 8254 pacing; board probe decodes model bits from the indirect ID register.
- Risks and study notes: chanlists must be consecutive and same-gain; no DMA path exists; the 16-bit `cio-das802/16` lacks a FIFO-empty bit, so interrupt draining relies on half-fifo behavior and special overflow handling.

## `sources/bpf-next/drivers/comedi/drivers/dmm32at.c`
- Purpose and integration: Diamond-MM-32-AT driver with AI insn/command support, AO writes, and a paged 8255 digital subdevice.
- Important symbols/configuration: board paging via `DMM32AT_CTRL_PAGE_*` is used to switch between core regs, 8254 regs, 8255 regs, and calibration space; AI setup uses `dmm32at_rangebits[]`, programmable low/high scan channels, FIFO reset/scan-enable control, and timer programming in `dmm32at_setaitimer()`.
- Risks and study notes: reset-time probing only succeeds when the board is jumpered for single-ended AI, as the comment notes; async AI only supports internal timer pacing; AO range tables expose all possibilities even though actual DAC ranges are jumper-selected.

## `sources/bpf-next/drivers/comedi/drivers/dt2801.c`
- Purpose and integration: command/response style driver for DT2801-series devices and DT01-EZ, focused on insn-based AI/AO/DIO.
- Important symbols/configuration: all board access goes through byte-oriented status/data handshakes (`dt2801_readdata*`, `dt2801_writedata*`, `dt2801_wait_for_ready()`); `dt2801_reset()` returns a firmware board code, and `probe_number_of_ai_chans()` probes usable AI channels by issuing device commands.
- Risks and study notes: protocol robustness depends on short polling timeouts and frequent resets after any error; there is no async command path; unknown board codes fall back to type 0 with a debug message rather than hard failure.

## `sources/bpf-next/drivers/comedi/drivers/dt2811.c`
- Purpose and integration: DT2811-PGH/PGL driver with single-sample AI, optional interrupt-driven continuous AI acquisition, AO, and 8-bit digital I/O.
- Important symbols/configuration: AI range tables encode fixed jumper-selected base ranges combined with programmable gain; `dt2811_ns_to_timer()` searches the board’s coarse mantissa/exponent timer grid; `dt2811_ai_cmd()` selects one of four board acquisition modes from `start_src` and `convert_src`.
- Risks and study notes: `len_chanlist` is set to 1, so async AI is effectively single-channel repeated sampling; external-clock mode treats `convert_arg` as a raw divisor with limited checking; AO ranges are exposed as all jumper-selected possibilities, not runtime-programmable settings.

## `sources/bpf-next/drivers/comedi/drivers/dt2814.c`
- Purpose and integration: minimal DT2814 AI-only driver with optional IRQ-driven timed acquisition.
- Important symbols/configuration: CSR bits are used directly for busy/finish/error and timed-trigger enable; `dt2814_ns_to_timer()` maps requested scan timing onto a coarse power-of-10 divider; async mode simply enables timed triggering in the CSR and consumes one sample per interrupt.
- Risks and study notes: range table is left as `range_unknown`; timer resolution is explicitly coarse and likely inaccurate; disabling timed mode triggers an extra sample, so cleanup depends on `dt2814_ai_clear()`.

## `sources/bpf-next/drivers/comedi/drivers/dt2815.c`
- Purpose and integration: AO-only DT2815 driver exposing 8 channels with per-channel voltage/current range tables and software readback.
- Important symbols/configuration: `dt2815_private` stores per-channel range-table pointers plus cached outputs; attach interprets options for voltage polarity, current-offset mode, firmware program, and per-channel voltage/current selection; output writes split 12-bit samples into two status-synchronized bytes.
- Risks and study notes: the write path hardcodes low-byte bit 0 even though the comment says it should select voltage vs current output; IRQ option is unused; board detection is minimal and initialization is slow, status-driven, and only lightly validated.

## `sources/bpf-next/drivers/comedi/drivers/dt2817.c`
- Purpose and integration: simple 32-line digital I/O driver for DT2817, implemented as one configurable DIO subdevice.
- Important symbols/configuration: direction is configured in 8-bit banks by `dt2817_dio_insn_config()`, which maps `io_bits` into the output-enable control register; `dt2817_dio_insn_bits()` writes and reads four adjacent byte ports as one 32-bit state.
- Risks and study notes: direction granularity is per bank, not per line; otherwise the implementation is intentionally small and direct.

## `sources/bpf-next/drivers/comedi/drivers/dt282x.c`
- Purpose and integration: large DT2821/DT282x family driver with AI, optional AO, DIO, and dual-DMA async support.
- Important symbols/configuration: board table drives AI width/channel count/speed/AO presence; `dt282x_private` shadows `ADCSR`, `DACSR`, and `SUPCSR` state and owns DMA bookkeeping; async AI/AO paths use ping-pong ISA DMA buffers plus `dt282x_ns_to_timer()` for the 4 MHz prescaled clock, while `dt282x_load_changain()` programs the hardware channel/gain list.
- Risks and study notes: file comment explicitly says simultaneous AI and AO commands are unsafe; async support requires an IRQ plus two DMA channels 5-7; AI/AO numeric conversion depends on jumper-selected encoding/range options, so user configuration must match hardware.
