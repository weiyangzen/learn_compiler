## `sources/bpf-next/drivers/comedi/drivers/adl_pci9111.c`
- PCI Comedi driver for ADLink PCI-9111HR with 4 subdevices: 16-ch AI, 1-ch AO, 16-bit DI, 16-bit DO. Core symbols are the PCI9111 register/bit macros, `pci9111_private_data` (`lcr_io_base`, `scan_delay`, chunk bookkeeping, bounce buffer), PLX9052 interrupt programming via `plx9050_interrupt_control()`, and AI command validation in `pci9111_ai_do_cmd_test()`.
- Integration is classic Comedi PCI auto-attach: BAR1 is PLX local config, BAR2 is device I/O, optional IRQ enables async AI with 8254 pacer support. Visible risks: driver is marked experimental, chanlist is tightly constrained (consecutive from channel 0, same range/aref), only one timer forces scan timing quantization, and FIFO-half-full handling has nontrivial sample discard logic when `scan_begin_src == TRIG_TIMER`.

## `sources/bpf-next/drivers/comedi/drivers/adl_pci9118.c`
- Larger ADLink PCI-9118 family driver supporting DG/HG/HR variants, AI/AO/DI/DO, IRQ and DMA. Key pieces are board descriptors (`pci9118_boardinfo`), DMA state (`pci9118_dmabuf`, `pci9118_private`), AMCC S5933 bus-master helpers, chanlist/range validation, and the multi-mode AI engine (`ai_do` modes 1-4, `ai_add_front/back`, `ai_n_realscanlen`, sample-hold support).
- It integrates as a shared implementation for manual attach and PCI auto-attach, with BAR0 for AMCC and BAR2 for board I/O, plus 8254 pacer allocation and optional DMA double-buffering. Main risks are high complexity in DMA/EOS alignment and external trigger cases, board-type ambiguity because all variants share the same PCI ID, and hardware rule coupling: no mixed bipolar/unipolar or DIFF/SE inputs, plus odd scan lengths can force padding or fallback to interrupt mode.

## `sources/bpf-next/drivers/comedi/drivers/adq12b.c`
- ISA Comedi driver for the MicroAxial ADQ12-B using jumper-selected I/O base, AI polarity, and AI input mode. Important symbols are the CTREG/STINR/OUTBR register map, cached `last_ctreg`, dual range tables, `adq12b_ai_insn_read()`’s mux-settle delay, and per-bit relay-style DO updates through `ADQ12B_OUTBR`.
- Integration is minimal and synchronous only: one AI subdevice, 5-bit DI, 8-bit DO, no pacer/cmd support despite timer register definitions. Study risk: reading `ADQ12B_ADLOW` both triggers and retriggers conversions, so acquisition sequencing depends on side effects rather than an explicit trigger register.

## `sources/bpf-next/drivers/comedi/drivers/adv_pci1710.c`
- Multi-board Advantech PCI-1710/1711/1713/1731 driver with AI, optional AO, DI/DO, and a user 8254 counter. Core symbols are the shared PCI171X register map, per-board range tables/flags, `pci1710_private` (`ctrl`, `ctrl_ext`, `mux_scan`, saved chanlist segment, AO range cache), AI chanlist normalization in `pci1710_ai_check_chanlist()`, and channel-tag verification in `pci1710_ai_read_sample()`.
- Integration uses PCI auto-config, BAR2 I/O, 10 MHz 8254 pacer, and optional IRQ-driven async AI with FIFO or per-sample wakeups. Visible risks: PCI-1710 vs PCI-1710HG cannot be distinguished by normal device ID matching, external-start logic is stateful (`ai_et`/`ctrl_ext`), and async AI depends on the hardware channel tag except on PCI-1713 where that validation is unavailable.

## `sources/bpf-next/drivers/comedi/drivers/adv_pci1720.c`
- Very small PCI auto-attach driver for the Advantech PCI-1720 AO board. Important symbols are the AO LSB/MSB/range/sync registers, the 4-entry AO range table, `pci1720_ao_insn_write()` for per-channel range programming plus 12-bit writes, and BoardID exposure as a 4-bit DI subdevice.
- Integration role is simple: 4-channel AO plus BoardID DI, with synchronized output explicitly disabled at attach. Risks/study notes: synchronized mode exists in hardware but is unsupported here, there is no output-state restore beyond software readback, and conversion timing is handled by a fixed `usleep_range(2, 100)` rather than any completion status.

## `sources/bpf-next/drivers/comedi/drivers/adv_pci1723.c`
- PCI-1723 driver providing 8-channel 16-bit AO and 16-channel grouped DIO. Important symbols are the AO control/sync/range/calibration-related register macros, `pci1723_dio_insn_config()` which configures direction by low/high byte groups, and `pci1723_auto_attach()` which force-initializes AO range/value state.
- It integrates as two subdevices under PCI auto-attach, using BAR2 and Comedi readback buffers. Risks: startup reprograms all AO channels to synchronous +/-10 V midscale then returns to async mode, so it does not preserve hardware state; TODOs in comments confirm missing milliamp ranges, startup state probing, and calibration support.

## `sources/bpf-next/drivers/comedi/drivers/adv_pci1724.c`
- PCI-1724U driver centered on 32 AO channels plus two calibration subdevices. The important abstraction is one shared write routine, `adv_pci1724_insn_write()`, with behavior selected by `s->private` holding `PCI1724_DAC_CTRL_MODE_NORMAL`, `_OFFSET`, or `_GAIN`; the DAC control register packs bank/channel/mode/data into a single 32-bit write after polling `PCI1724_SYNC_CTRL_DACSTAT`.
- Integration is PCI auto-attach with three subdevices: user AO, offset calibration, and gain calibration; BoardID is only logged. Risks/study notes: calibration writes can materially change output transfer functions, writes always disable synchronous mode first, and there is no attach-time normalization or readback from actual hardware state beyond Comedi caches.

## `sources/bpf-next/drivers/comedi/drivers/adv_pci1760.c`
- Command-protocol driver for Advantech PCI-1760 relay/isolated DI hardware. Core pieces are the outgoing/incoming mailbox register map, `pci1760_cmd()`/`pci1760_send_cmd()` timeout-retry logic, command constants for DO/PWM/counter/filter features, and PWM configuration implemented via `insn_config` rather than a streaming engine.
- Integration exposes 8 DI, 8 DO, 2 PWM channels, and a placeholder unused counter subdevice under PCI auto-attach. Risks: almost all functionality depends on mailbox command success with tight polling timeouts, reset sequences ignore command failures, and large parts of board capability exist in command constants but are not surfaced as Comedi subdevices.

## `sources/bpf-next/drivers/comedi/drivers/adv_pci_dio.c`
- Data-driven family driver for many Advantech PCI DIO boards. Important symbols are `dio_boardtype` and its subdevice/IRQ descriptors, byte-vs-word DI/DO helpers, edge-triggered async support on IRQ pseudo-DI subdevices (`pci_dio_asy_cmd*`), and `pci_dio_override_cardtype()` which probes PCI-1753E expansion hardware by temporary PCI BAR access.
- Integration role is broad: it builds combinations of pure DI/DO banks, 8255 groups, BoardID DI, optional 8254 timer, and IRQ-trigger subdevices under one PCI driver. Risks/study notes: correctness is table-driven and board-specific, interrupt logic only exists for some models, and PCI-1753E detection relies on magic undocumented-style register behavior noted as derived from another driver.

## `sources/bpf-next/drivers/comedi/drivers/aio_aio12_8.c`
- Legacy ISA driver for three related ACCES PC/104 boards (AIO12-8, AI12-8, AO12-4). Important symbols are the register map for ADC/DAC/8254/8255, board capability table `board_types`, synchronous AI using `AIO12_8_ADC_MODE_NORMAL | ... | RANGE | CHAN`, bipolar `comedi_offset_munge()`, and AO writes gated by `AIO12_8_DAC_ENABLE_REF_ENA`.
- Integration creates up to four subdevices: AI, AO, 8255 DIO, and 8254 counter; only synchronous operations are implemented. Risks: many interrupt-related registers are defined but unused, AI always uses internal timing with polling, and the counter subdevice only supports clock-source query for channel 1’s fixed 1 MHz source.

## `sources/bpf-next/drivers/comedi/drivers/aio_iiro_16.c`
- ISA driver for a 16-relay/16-isolated-input ACCES board. Important symbols are the split relay/input register map, `aio_iiro_16_read_inputs()`, optional change-of-state IRQ handling in `aio_iiro_16_cos()`, and the async sample format which ORs raw DI state with status bits shifted into the upper halfword.
- Integration provides one DO and one DI subdevice, with the DI upgraded to `SDF_CMD_READ | SDF_LSAMPL` if a supported legacy IRQ is configured. Risks/study notes: IRQ enable/disable is done by port read/write side effects, async streaming is event-only (fixed trigger semantics), and there is no filtering/debounce in visible code.

## `sources/bpf-next/drivers/comedi/drivers/amcc_s5933.h`
- Register-definition header for the AMCC S5933 PCI controller used by several Comedi drivers, especially DMA-capable ones like `adl_pci9118.c`. It defines PCI and add-on register offsets, mailbox/FIFO/DMA registers, interrupt-control bits, NVRAM command bits, and convenience constants such as `EN_A2P_TRANSFERS`, `RESET_A2P_FLAGS`, `ANY_S593X_INT`, `MASTER_ABORT_INT`, and `TARGET_ABORT_INT`.
- Its integration role is ABI-level: drivers treat these macros as the hardware contract for bus-master setup, interrupt acknowledgment, and DMA error handling. Study note: the header itself flags some bits as coming from “various different registers” and needing cleanup, so consumers may rely on historically accreted, not strongly typed, register semantics.

## `sources/bpf-next/drivers/comedi/drivers/amplc_dio200.c`
- ISA front-end for Amplicon 200-series digital I/O boards. Nearly all device behavior is encoded in `dio200_isa_boards[]`: subdevice type ordering, register offsets, interrupt-source masks, and whether clock/gate or interrupt source control registers exist.
- Integration is thin: `dio200_attach()` only claims the I/O region and delegates to `amplc_dio200_common_attach()`. Study note: board-table accuracy is the main risk surface here, because runtime logic is almost entirely in the common helper.

## `sources/bpf-next/drivers/comedi/drivers/amplc_dio200.h`
- Shared internal header for ISA and PCI(e) DIO200 drivers. It defines the subdevice-type enum (`sd_intr`, `sd_8255`, `sd_8254`, `sd_timer`), board metadata (`mainbar`, `sdtype[]`, `sdinfo[]`, feature flags), and public helper entry points `amplc_dio200_common_attach()` and `amplc_dio200_set_enhance()`.
- Integration role is structural: both ISA and PCI(e) front-ends depend on this exact layout to describe board topology to the common implementation. Risk/study note: because `sdinfo[]` is overloaded by subdevice type, consumers must interpret it consistently or subdevice construction breaks silently.

## `sources/bpf-next/drivers/comedi/drivers/amplc_dio200_common.c`
- Core implementation shared by DIO200 ISA/PCI(e) drivers. Important pieces are the I/O-vs-MMIO helpers with PCIe offset shifting, interrupt pseudo-subdevice logic (`dio200_subdev_intr_*`), clock/gate source routing for 8254 counters, 8255 DIO direction/state handling, and the PCIe-only 32-bit timestamp timer subdevice (`DIO200_TS_*`).
- Integration role is high: it allocates and initializes all Comedi subdevices based on `dio200_board` descriptors, and requests the shared IRQ if an interrupt subdevice exists. Risks: only one `read_subdev`/interrupt stream is supported per device, interrupt handling depends on temporarily disabling enabled sources to clear latched status, and PCIe “enhanced” register spacing means offset math is easy to misuse when extending the driver.

## `sources/bpf-next/drivers/comedi/drivers/amplc_dio200_pci.c`
- PCI/PCIe front-end for Amplicon DIO200-family boards. Important symbols are the PCI board table `dio200_pci_boards[]`, BAR selection via `mainbar`, `dio200_pcie_board_setup()` writing `0x80` to BAR0+0x50 for FPGA bridge interrupt enable, and subsequent enabling of “enhanced” features through `amplc_dio200_set_enhance(dev, 1)`.
- Integration is straightforward after PCI enable/remap: it picks I/O or MMIO access based on BAR flags and then delegates to the common attach path with the shared IRQ. Risks/study notes: PCIe setup relies on board-specific magic registers and minimum BAR sizing assumptions; failures here would affect all later interrupt-driven behavior.

## `sources/bpf-next/drivers/comedi/drivers/amplc_pc236.c`
- Very small ISA front-end for the Amplicon PC36AT. It allocates `pc236_private`, claims the legacy I/O region, and hands off to `amplc_pc236_common_attach()` with the requested IRQ.
- Integration role is only board naming and legacy attach glue; all real 8255 and interrupt-subdevice behavior lives in the common helper. Study note: this file matters mostly as the ISA counterpart to the shared `pc236` framework.

## `sources/bpf-next/drivers/comedi/drivers/amplc_pc236.h`
- Shared header for ISA/PCI PC236-family support. The key API is `struct pc236_board`, which supplies optional callback hooks `intr_update_cb` and `intr_chk_clr_cb` for board-specific interrupt enable/ack handling, plus `struct pc236_private` for PLX local-config base and software IRQ-enable state.
- Integration role is an internal contract between common logic and board-specific front-ends. Risk/study note: callbacks are optional, so common code must handle boards with and without explicit interrupt-clear hardware.

## `sources/bpf-next/drivers/comedi/drivers/amplc_pc236_common.c`
- Common implementation for PC236-style boards: always creates an 8255 DIO subdevice and, if an IRQ is available, a second pseudo-DI interrupt subdevice. Important functions are `pc236_intr_update()`, `pc236_intr_check()`, fixed-trigger `pc236_intr_cmdtest()`, and `pc236_interrupt()` which pushes a zero-valued sample just to wake readers.
- Integration role is to abstract board-specific interrupt wiring behind callbacks while keeping Comedi semantics simple. Risks: the interrupt subdevice carries no payload beyond event occurrence, handler correctness depends on callback-based source clearing when present, and without IRQ the second subdevice is explicitly unused.

## `sources/bpf-next/drivers/comedi/drivers/amplc_pc263.c`
- Simple ISA driver for the Amplicon PC263 16-relay board. The only important implementation is `pc263_do_insn_bits()`, which mirrors Comedi DO state to two 8-bit output registers and returns cached state; attach also seeds `s->state` from hardware.
- Integration is one DO subdevice under legacy attach with no interrupts, timers, or secondary configuration. Study note: this is a clean example of a minimal relay board mapping into Comedi’s `insn_bits` model.
