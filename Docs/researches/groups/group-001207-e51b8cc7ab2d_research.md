## `sources/bpf-next/drivers/comedi/drivers/ni_mio_common.c`
- Shared core for NI DAQ-STC/M-series Comedi drivers; explicitly intended to be `#include`d by board-bus wrappers. It centralizes subdevice setup, register access, AI/AO/DIO command engines, DMA, routing, calibration, EEPROM, serial, RTSI/PFI, GPCT, and IRQ handling.
- Important symbols/config:
  `ni_gainlkup` and `ni_range_lkup` translate board gain tables into hardware gain codes and Comedi ranges.
  `ni_writel/ni_writew/...` and `ni_stc_readw/ni_stc_writew/...` abstract MMIO vs port-I/O and E-series windowed STC vs M-series direct register maps.
  `m_series_stc_{read,write}_regmap` is the key M-series compatibility layer.
  `ni_set_bitfield()` maintains soft copies of shared registers such as interrupt enables and DMA selectors.
- AI path: `ni_ai_reset()`, `ni_ai_cmdtest()`, `ni_ai_cmd()`, `ni_ai_insn_read()`, `ni_ai_munge()`, FIFO drain helpers, and `shutdown_ai_command()` implement both single-shot and streaming capture. There are many board-specific branches for 611x, 6143, 622x/625x/628x, and DMA vs non-DMA behavior.
- AO path: `ni_ao_reset()`, `ni_ao_cmdtest()`, `ni_ao_cmd()`, `ni_ao_arm()`, `ni_ao_insn_write()`, plus M-series vs older AO channel/range configuration. Command setup is split into small DAQ-STC-oriented helpers for trigger, counters, update source, channel order, stop conditions, FIFO mode, and interrupts.
- DMA/integration: under `PCIDMA`, MITE channel request/release/setup exists for AI, AO, GPCT, and correlated DIO. `ni_E_init()` allocates/initializes all subdevices and wires command callbacks; `ni_E_interrupt()` fans out interrupt status to AI/AO/GPCT/CDIO handlers.
- Dependencies visible here: Comedi core buffer/cmd APIs, `comedi_8255`, MITE DMA support, NI routing helpers (`ni_assign_device_routes`, `ni_route_to_register`, etc.), NI counter/timer helpers (`ni_tio_*`), and many `ni_stc.h` register/macros supplied by includers.
- Risks/study notes:
  locking is intricate (`window_lock`, `soft_reg_copy_lock`, `mite_channel_lock`, `dev->spinlock`) and easy to break;
  many comments note uncertain or board-specific behavior;
  611x/6143 FIFO ordering and “stranded sample” handling are fragile;
  routing code uses reference-counted intermediate muxes (`RGOUT0`, `RTSI_BRD`) and special contracts from `ni_routes.c`.
  Best reading order: `ni_E_init()` -> subdevice callbacks -> `ni_E_interrupt()` -> routing helpers.

## `sources/bpf-next/drivers/comedi/drivers/ni_mio_cs.c`
- Thin PCMCIA wrapper for DAQCard E-series boards. The real functionality comes from including `ni_mio_common.c`; this file mostly supplies board metadata, PCMCIA resource acquisition, and driver registration.
- Important symbols/config:
  `ni_boards[]` defines per-card capabilities used by the shared core: channel counts, FIFO depths, gain tables, AO properties, speed limits, and CALDAC types.
  `ni_getboardtype()` matches `link->card_id` to a board entry.
  `mio_pcmcia_config_loop()` probes 16-bit I/O windows in `0x20` steps from `0x000` to `0x3e0`.
- Integration role:
  `mio_cs_auto_attach()` identifies the board, enables PCMCIA resources, requests IRQ, allocates `ni_private`, and then calls `ni_E_init(dev, 0, 1)`.
  `mio_cs_detach()` delegates shared cleanup to `mio_common_detach()` and disables the PCMCIA function.
- Dependencies visible here: `comedi_pcmcia`, `comedi_8255`, `ni_stc.h`, and the shared common core via textual inclusion.
- Risks/study notes:
  this path is non-DMA/non-MMIO, so common code follows the port-I/O branches;
  some board comments explicitly say specs are inaccurate;
  the attach path assumes successful manual I/O window probing rather than firmware-style discovery.

## `sources/bpf-next/drivers/comedi/drivers/ni_pcidio.c`
- Separate Comedi PCI driver for NI digital-only high-speed boards (`PCI-DIO-32HS`, `PXI/PCI-6533`, `PCI-6534`). It exposes one 32-bit DIO subdevice and supports async timed input, primarily through DMA.
- Important symbols/config:
  the large register block at top documents the device programming model;
  `USE_DMA` selects DMA-centric behavior and changes interrupt enables via `INT_EN`;
  `nidio_board` captures board traits, including `uses_firmware` for `PCI-6534`;
  `nidio96_private` stores MITE state and cached mode bits.
- Data path:
  `ni_pcidio_insn_config()` / `ni_pcidio_insn_bits()` handle simple per-line direction and I/O.
  `ni_pcidio_cmdtest()` validates only `TRIG_NOW|TRIG_INT` start, `TRIG_TIMER|TRIG_EXT` scan clock, `TRIG_COUNT|TRIG_NONE` stop.
  `ni_pcidio_cmd()` programs protocol registers for either internal-REQ timed input or external-REQ input, then arms DMA/interrupts.
  `nidio_interrupt()` acknowledges MITE link completion, drains FIFO if needed, and reports EOA/error events.
- DMA/firmware integration:
  `setup_mite_dma()` allocates a MITE channel constrained to channels 1..2, arms it, and ties it to the Comedi buffer.
  `pci_6534_upload_firmware()` loads three firmware images in sequence using `comedi_load_firmware()`, with explicit FPGA reset/load handshakes.
- Dependencies visible here: `comedi_pci`, MITE DMA API, PCI firmware loading helpers, and Linux IRQ/scheduling APIs.
- Risks/study notes:
  comments admit support is limited to simple DIO and timed input; handshaking modes are not implemented;
  interrupt code has hard work caps and may shut interrupts off on overload;
  there is an explicit `XXX need to byteswap sync'ed dma`;
  firmware binaries are external runtime dependencies for `PCI-6534`.

## `sources/bpf-next/drivers/comedi/drivers/ni_pcimio.c`
- PCI/PCIe/PXI/PXIe wrapper for the shared NI MIO core. It contributes the very large board capability table, enables `PCIDMA`, does MITE setup, and adds a few PCI/M-series-specific helpers before deferring to `ni_mio_common.c`.
- Important symbols/config:
  `ni_boards[]` is the main hardware manifest: device name, channel/fifo/speed/range metadata, register-family tags (`reg_type`), DIO width, alt routing aliases, and calibration model.
  Local range tables such as `range_ni_E_ao_ext`, `range_ni_M_628x_ao`, and `range_ni_M_625x_ao` cover AO ranges not shared with the common file.
  `pcimio_{ai,ao,gpct0,gpct1,dio}_change()` connect Comedi buffer changes to MITE rings.
- PCI-specific helpers:
  `m_series_init_eeprom_buffer()` temporarily remaps a MITE window to read M-series EEPROM into RAM for later `insn_read`.
  `init_6143()` performs 6143-only hardware setup: disables interrupts, configures DMA mode/pipeline delay/EOC/fifo flags, and resets calibration relay state.
- Integration role:
  `pcimio_auto_attach()` enables PCI resources, allocates `ni_private`, attaches MITE, sets `devpriv` feature flags from `reg_type`, allocates all MITE rings, runs M-series/6143 special init, requests IRQ, calls `ni_E_init()`, then installs `buf_change` hooks on DMA-backed subdevices.
  `pcimio_detach()` frees IRQ, rings, MITE, MMIO mapping, and common counter state.
- Dependencies visible here: `comedi_pci`, `ni_stc.h`, `mite.h`, endian helpers, and the shared included common implementation.
- Risks/study notes:
  correctness heavily depends on the board table and `reg_type` bits, because the common file dispatches many hardware behaviors from those flags;
  EEPROM init directly manipulates MITE window registers, so ordering matters;
  some boards use `alt_route_name`, so routing support may intentionally alias another board’s route table.

## `sources/bpf-next/drivers/comedi/drivers/ni_routes.c`
- Routing helper module that maps NI global signal names to hardware selector values and board-valid route sets. It is the source of the high-level routing used by the NI MIO driver’s RTSI/PFI/global route APIs.
- Important symbols/config:
  `ni_assign_device_routes()` binds two independent tables into `ni_route_tables`: per-family route-value matrix and per-board valid-route list.
  `ni_get_valid_routes()` and `ni_count_valid_routes()` implement route enumeration for `INSN_DEVICE_CONFIG_GET_ROUTES`.
  `ni_is_cmd_dest()` marks destinations that are only configurable indirectly through `comedi_cmd` trigger arguments.
- Lookup/search mechanics:
  `ni_sort_device_routes()` sorts destination route sets and per-destination source lists at module init.
  `ni_find_route_set()` and `ni_route_set_has_source()` use `bsearch()` over those sorted arrays.
  `ni_lookup_route_register()` converts a raw `(src,dest)` pair into a selector without checking board validity.
  `ni_route_to_register()` validates against board routes and also encodes indirect RTSI cases: direct selector, `RGOUT0` selector, or `BIT(6)` to mean “requires RTSI_BRD mux”.
  `ni_find_route_source()` reverses a selector back into a global source name.
- Dependencies visible here: generated/static routing data from `ni_routing/ni_route_values.h` and `ni_routing/ni_device_routes.h`, plus channel classification macros from the NI routing headers.
- Risks/study notes:
  tables are sentinel-terminated and depend on `module_init()` sorting before lookups;
  route assignment can fail partially, leaving only one of the tables populated;
  indirect RTSI semantics are nontrivial and are relied on explicitly by `ni_mio_common.c`’s `connect_route()` / `disconnect_route()` logic.
