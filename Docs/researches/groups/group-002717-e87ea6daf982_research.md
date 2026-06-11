## `sources/bpf-next/drivers/net/wan/farsync.c`
- Purpose: PCI WAN/HDLC driver for FarSync T-series cards. It manages card reset/download/startup, shared-memory descriptor rings, interrupt handling, optional PLX9054 DMA, generic HDLC integration, and private ioctls for firmware/configuration.
- Important symbols/config: `FST_MAX_PORTS`, `FST_MAX_CARDS`, `SMC_VERSION`, `FST_MEMSIZE`, shared-memory structs (`txdesc`, `rxdesc`, `fst_shared`), mailbox commands (`STARTPORT`, `STOPPORT`, `ABORTTX`), module params (`fst_txq_low/high`, `fst_max_reads`, exclusion list), and card/port state structs (`fst_card_info`, `fst_port_info`).
- Dependencies: PCI core, generic HDLC (`alloc_hdlcdev`, `register_hdlc_device`, `hdlc_ioctl`, `hdlc_type_trans`), netdevice APIs, coherent DMA, tasklets, low-level I/O (`readb/writeb`, `outl/outw`), and the user/kernel ABI in `farsync.h`.
- Integration role: bridges firmware-owned shared memory and Linux networking. Open/close maps to mailbox start/stop, RX/TX rings feed skb traffic, custom ioctls expose firmware download/reset/configuration, and TE1 alarm/V.24 signal changes drive carrier state.
- Risks: global tasklets and global work bitmaps are shared across all cards, but `fst_remove_one()` kills those global tasklets during removal of a single card, which can disrupt remaining cards. `no_of_cards_added` only increments, so repeated hotplug/removal can eventually exhaust the lifetime card index space even if few cards remain. DMA channels are card-global, so one RX and one TX DMA transfer serialize all ports on a card. Error handling/state transitions are firmware-coupled and largely trust the shared-memory contract.
- Study notes: the core execution path is `fst_intr()` -> queued bottom halves -> `fst_intr_rx()` / `do_bottom_half_tx()`. TX uses a software queue per port plus a 2-entry firmware ring. RX assumes one full frame per hardware buffer and treats multi-buffer frames as errors. The private ioctl path also doubles as firmware loader/control surface.

## `sources/bpf-next/drivers/net/wan/farsync.h`
- Purpose: user-visible ABI and shared constants for the FarSync driver: ioctl numbers, config/status structure, card/port types, clocking/protocol enums, and debug bit definitions.
- Important symbols/config: `FSTWRITE`, `FSTCPURESET`, `FSTCPURELEASE`, `FSTGETCONF`, `FSTSETCONF`; `struct fstioc_write`; `struct fstioc_info`; validity mask bits `FSTVAL_*`; card types `FST_TYPE_*`; states `FST_*`; interface/protocol/clock/V.24/TE1 configuration enums.
- Dependencies: consumed by `farsync.c` and by user space issuing private ioctls; several values are explicitly coupled to firmware/shared-memory semantics.
- Integration role: this is the stable control/status contract between applications and the driver, especially for firmware download and TE1/X.21/V.35/V.24 configuration reporting.
- Risks: many constants are dual-use with firmware, so changing numeric values would be ABI and firmware compatibility breakage. `struct fstioc_info` is broad and mixes generic status with card-family-specific TE1 fields, so callers must honor `valid`.
- Study notes: the driver has largely moved normal link settings to generic HDLC ioctls; this header keeps the private management plane and legacy/board-specific controls.

## `sources/bpf-next/drivers/net/wan/framer/Kconfig`
- Purpose: Kconfig entry for the generic framer subsystem and the Lantiq PEF2256 implementation.
- Important symbols/config: `FRAMER` (tristate umbrella), hidden `GENERIC_FRAMER`, and `FRAMER_PEF2256` with `OF`, `HAS_IOMEM`, `MFD_CORE`, and `REGMAP_MMIO` dependencies/selects.
- Dependencies: device tree is required for PEF2256; subsystem users are expected to select `FRAMER`.
- Integration role: gates compilation of the framework core and provider driver used by WAN/HDLC consumers such as framer-aware line-interface drivers.
- Risks: `GENERIC_FRAMER` is hidden and only brought in by users/providers, so consumer configs must select the subsystem correctly.
- Study notes: the help text defines the subsystem boundary clearly: framers expose E1/T1 line-facing control/status to other kernel users.

## `sources/bpf-next/drivers/net/wan/framer/Makefile`
- Purpose: build wiring for the framer subsystem.
- Important symbols/config: `framer-core.o` behind `CONFIG_GENERIC_FRAMER`; `pef2256/` behind `CONFIG_FRAMER_PEF2256`.
- Dependencies: follows Kconfig decisions directly.
- Integration role: keeps the generic framework separate from concrete provider implementations.
- Risks: none in the file itself; it is straightforward build glue.
- Study notes: useful for understanding that the subsystem core and the PEF2256 provider are decoupled objects.

## `sources/bpf-next/drivers/net/wan/framer/framer-core.c`
- Purpose: generic framer framework implementing framer objects, runtime-power helpers, init/power/config/status APIs, notifier delivery, device-tree lookup/provider registration, and devm wrappers.
- Important symbols/config: `struct class framer_class`, provider list and mutex, `framer_init()/exit()/power_on()/power_off()`, notifier APIs, `framer_get()/put()`, `framer_create()/destroy()`, provider registration helpers, and polling support via `FRAMER_FLAG_POLL_STATUS`.
- Dependencies: generic device core, devres, OF phandles, device links, runtime PM, optional regulator named `"framer"`, notifier chains, workqueues, and exported kernel framer headers.
- Integration role: sits between provider drivers (for example `pef2256.c`) and consumer drivers (for example `fsl_qmc_hdlc.c`). It standardizes lifecycle, power, lookup, and status propagation.
- Risks: lifecycle counters `init_count` and `power_count` are decremented without local misuse guards, so bad caller sequencing can underflow logically. Polling requeues itself every second until explicitly canceled. `framer_provider_of_lookup()` returns `-EPROBE_DEFER` for “provider not yet present”, so consumers must tolerate deferral-heavy probe order.
- Study notes: lookup flow is OF-centric: `framer_get()` -> phandle/parent resolution -> provider `of_xlate()` -> `get_device()`/`module_get()`/`device_link_add()`. Status change delivery can be interrupt-driven (`framer_notify_status_change()`) or polling-driven when providers set `FRAMER_FLAG_POLL_STATUS`.

## `sources/bpf-next/drivers/net/wan/framer/pef2256/Makefile`
- Purpose: build wiring for the PEF2256 framer driver.
- Important symbols/config: `framer-pef2256.o` composed from `pef2256.o`.
- Dependencies: enabled only by `CONFIG_FRAMER_PEF2256`.
- Integration role: packages the provider implementation as a dedicated module/object.
- Risks: none in the file itself.
- Study notes: all substantive logic lives in `pef2256.c`, with register definitions split into `pef2256-regs.h`.

## `sources/bpf-next/drivers/net/wan/framer/pef2256/pef2256-regs.h`
- Purpose: register and bitfield definitions for the Lantiq/Infineon PEF2256 (FALC56) framer.
- Important symbols/config: register offsets (`PEF2256_*`), version IDs (`VSTR`, `WID`), line/system/framing control fields (`FMR*`, `LIM*`, `SIC*`, `CMR*`, `GCR`), interrupt registers/masks, and split-field helpers for system/data rates.
- Dependencies: `linux/bitfield.h` macros are used heavily for compile-time field composition.
- Integration role: this is the hardware contract used by `pef2256.c` to program E1 mode, LOS/AIS detection, clocks, line interface, and interrupt handling.
- Risks: several fields differ by chip revision (`1.2` vs `2.x`), and some logical fields span multiple registers (`SSD` across `FMR1` and `SIC1`), so misprogramming version-specific sequences is easy.
- Study notes: the header encodes the datasheet structure cleanly; focus on `FMR1/FMR2`, `LIM*`, `SIC*`, `CMR*`, `GCR`, `GIS/ISR*`, and revision detection if tracing bring-up.

## `sources/bpf-next/drivers/net/wan/framer/pef2256/pef2256.c`
- Purpose: platform/regmap-based PEF2256 provider driver. It detects silicon version, parses DT/clocking, programs E1 operating mode, handles LOS/AIS interrupts, creates a generic framer device, and spawns related MFD children.
- Important symbols/config: `struct pef2256`, version detection (`pef2256_get_version()`), GCM clock tables, E1 setup pipeline (`pef2256_setup_e1_*()`), IRQ path (`pef2256_irq_handler()` / `pef2256_isr2_handler()`), DT parser `pef2556_of_parse()`, and `pef2256_framer_ops`.
- Dependencies: framer core/provider API, clocks (`mclk`, `sclkr`, `sclkx`), optional reset GPIO, regmap-mmio, OF properties (`lantiq,data-rate-bps`, `lantiq,clock-falling-edge`, `lantiq,channel-phase`), interrupts, and MFD core.
- Integration role: acts as the framer provider for consumers that need E1 line control/status. It also exposes a sysfs `version` attribute and creates child devices for pinctrl/audio codec functions.
- Risks: low-level regmap helpers ignore `regmap_*` return values, so bus/access failures are silently lost. Only E1 is supported in the framer ops even though the register layer includes T1/J1 framing concepts. `device_create_file()` return value is ignored, so sysfs exposure can fail silently.
- Study notes: bring-up order is clocks/reset -> version detect -> DT parse -> framer create -> IRQ mask/clear -> IRQ request -> default E1 programming -> provider registration. Carrier is derived from `FRS0` LOS/AIS bits and pushed upward via `framer_notify_status_change()`.

## `sources/bpf-next/drivers/net/wan/fsl_qmc_hdlc.c`
- Purpose: HDLC netdevice driver for Freescale QMC channels, optionally backed by a framer device for E1/T1 line status/configuration.
- Important symbols/config: `struct qmc_hdlc_desc`, `struct qmc_hdlc`, framer helpers (`qmc_hdlc_framer_*`), DMA-backed RX/TX queueing, timeslot translation helpers (`qmc_hdlc_xlate_slot_map()` / `qmc_hdlc_xlate_ts_info()`), ioctl handling for TE1 settings, and `qmc_hdlc_attach()` parity/CRC selection.
- Dependencies: generic HDLC core, QMC channel API (`qmc_chan_*`), DMA mapping, framer core, platform/OF, netdevice, and TE1 ioctl structs from the HDLC interface ABI.
- Integration role: converts QMC channel read/write completions into skb RX/TX, maps QMC timeslot masks to Linux `slot_map`, and synchronizes carrier/interface settings with an optional framer referenced by `"fsl,framer"`.
- Risks: `qmc_hdlc_framer_get_iface()` has no `default` for unknown `config.iface`, so future/new framer interface enums would leave `*if_iface` undefined. Descriptor ownership is simple fixed-size rings, so `-EBUSY` from QMC submission directly drives queue backpressure. Carrier updates depend on framer notifier correctness when a framer is present.
- Study notes: probe flow is QMC channel lookup -> mode/timeslot validation -> optional framer get/init -> `alloc_hdlcdev()`/register. Open flow is framer power-on/notifier registration -> `hdlc_open()` -> QMC parameter programming -> RX descriptor priming -> channel start.

## `sources/bpf-next/drivers/net/wan/fsl_ucc_hdlc.c`
- Purpose: QUICC Engine UCC-based HDLC driver using QE UCC fast/TDM blocks, DMA buffer descriptors, and optional TDM/TSA routing.
- Important symbols/config: `utdm_primary_info`, `uhdlc_init()`, descriptor-ring setup in MURAM/coherent memory, TX/RX completion paths (`hdlc_tx_done()`, `hdlc_rx_done()`), NAPI poll/IRQ handlers, clock/loopback/HDLC-bus modes, PM suspend/resume state save/restore, and OF-based probe.
- Dependencies: QE/UCC/TDM subsystem APIs, MURAM allocators, coherent DMA, generic HDLC, platform/OF resource parsing, IRQs, NAPI, and private layout definitions from `fsl_ucc_hdlc.h`.
- Integration role: this is the hardware-facing engine for QE UCC HDLC ports. It configures UCC/TDM/QE registers, maintains BD rings in DMA memory, and presents a generic HDLC netdevice.
- Risks: visible remove path does not unregister the HDLC device or free the netdev allocated in probe, which looks like a real teardown leak/bug. `hdlc_map_iomem()` does global compatible-node lookups and raw `ioremap()`, so it is fragile in multi-instance systems and bypasses normal per-device resource management. The driver mixes old-style manual lifetime handling with many hardware-specific side effects, so unwind correctness matters.
- Study notes: `uhdlc_init()` is the key bring-up routine: UCC init -> optional TDM init -> PRAM/MURAM/BD allocation -> RX/TX buffer layout -> descriptor programming. TX copies skb payloads into a preallocated coherent TX area instead of mapping skb pages directly. RX path reconstructs packets from fixed-size ring buffers and strips HDLC framing/CRC depending on device type.

## `sources/bpf-next/drivers/net/wan/fsl_ucc_hdlc.h`
- Purpose: QE UCC HDLC private header defining register/BD/driver-private layout and constants used by `fsl_ucc_hdlc.c`.
- Important symbols/config: `struct ucc_hdlc_param` (QE protocol parameter RAM), `struct ucc_hdlc_private`, ring sizes (`TX_BD_RING_LEN`, `RX_BD_RING_LEN`), buffer sizes, HDLC header/CRC constants, CRC presets, and queue-state fields for suspend/resume.
- Dependencies: QE IMMR/QE/UCC/UCC-fast headers and netdevice/skbuff types.
- Integration role: captures the ABI between the driver C file and the QE hardware programming model, especially PRAM layout and in-memory queue bookkeeping.
- Risks: many constants are hard-coded for one queue geometry and one receive buffer size; changing them affects PRAM programming, DMA memory sizing, and BD arithmetic together.
- Study notes: read this header alongside `uhdlc_init()` and the PM code; it explains what state must persist across init/open/suspend/resume.

## `sources/bpf-next/drivers/net/wan/hd64570.c`
- Purpose: core logic for the Hitachi HD64570 SCA WAN/HDLC driver using onboard RAM windows for descriptor rings and frame buffers.
- Important symbols/config: interrupt synthesis (`sca_intr_status()`), ring math helpers (`next_desc()`, `desc_abs_number()`, `desc_offset()`), window-aware descriptor/buffer accessors, port/carrier setup, RX/TX DMA interrupt handlers, `sca_open()/sca_close()/sca_attach()/sca_xmit()`, and partial RAM detection/init helpers.
- Dependencies: generic HDLC, netdevice, low-level MMIO/PIO access macros from `hd64570.h`, and card/port structures defined elsewhere in the same driver family.
- Integration role: implements the per-port packet engine for HD64570-based boards: it configures MSCI/DMA channels, maps link status to carrier, copies frames between skbs and board RAM, and services DMA/MSCI interrupts.
- Risks: heavy reliance on banked/windowed RAM means any page-selection mistake can corrupt unrelated buffers or descriptor state. RX error recovery uses partial-frame state (`rxpart`) across interrupts, which is subtle and easy to regress. This visible subset is only the engine layer; probe/board glue is not shown here.
- Study notes: the main flow is `sca_init_port()` for ring programming, `sca_open()` for channel mode/interrupt enable, `sca_intr()` for dispatch, and `sca_xmit()` for RAM copy plus descriptor publish. Unlike modern DMA-map drivers, payload movement is explicit board-RAM copying.

## `sources/bpf-next/drivers/net/wan/hd64570.h`
- Purpose: register, descriptor, and bit definitions for the Hitachi HD64570 SCA in CPU modes 0/1.
- Important symbols/config: MSCI, timer, DMA register offsets; descriptor struct `pkt_desc`; RX/TX status bits; DMA interrupt/status/control bits; HDLC mode/CRC/encoding constants; and clock-source encodings.
- Dependencies: used directly by `hd64570.c` and likely board-specific wrappers around the generic SCA engine.
- Integration role: provides the hardware vocabulary for programming MSCI channels, DMA engines, and buffer descriptor rings.
- Risks: this file is effectively hardware ABI. Descriptor and status definitions must match the chip manual exactly; any mismatch breaks RX/TX completion logic in the C file.
- Study notes: the most important groups for code tracing are `pkt_desc`, `ST_*`, `DSR_*`, `DIR_*`, `MD0/MD2`, and the clock-source macros used by `sca_set_port()`/`sca_open()`.

## `sources/bpf-next/drivers/net/wan/hd64572.c`
- Purpose: newer SCA-II (HD64572) engine with similar HDLC functionality to `hd64570.c`, but using direct RAM mapping and NAPI-based RX/TX servicing.
- Important symbols/config: NAPI weight, register access macros, interrupt enable/disable helpers, descriptor/buffer address math, `sca_init_port()`, `sca_rx_done()`, `sca_tx_done()`, `sca_poll()`, `sca_intr()`, `sca_open()/sca_close()/sca_attach()/sca_xmit()`, and RAM detection/init helpers.
- Dependencies: generic HDLC, netdevice/NAPI, low-level MMIO macros from `hd64572.h`, and card/port types defined elsewhere in the driver family.
- Integration role: provides the packet engine for HD64572-based adapters, including DMA ring programming, carrier handling, interrupt moderation via NAPI, and data copy between skbs and on-card RAM.
- Risks: magic interrupt masks in `enable_intr()/disable_intr()` are channel-dependent and non-self-describing, so they are easy to break. TX completion logic keys off `ST_TX_OWNRSHP`, so descriptor status semantics must stay exact. As with the HD64570 file, this prompt only shows the engine portion, not full device instantiation.
- Study notes: compared with `hd64570.c`, the notable changes are direct 32-bit register access, NAPI receive polling, and simpler RAM access without page window switching. The overall descriptor-ring model remains the same.

## `sources/bpf-next/drivers/net/wan/hd64572.h`
- Purpose: register and constant definitions for the Hitachi/Renesas HD64572 SCA-II, including MSCI, DMA, status counters, and descriptor layout.
- Important symbols/config: register offsets/macros (`M_REG`, `DRX_REG`, etc.), MSCI mode/status/interrupt bits, DMA registers and `pkt_desc`, packet status bits, timer/clock constants, and command codes (`CMD_*`).
- Dependencies: consumed by `hd64572.c`; encodes the chip’s programming model for 32-bit SCA-II access.
- Integration role: defines the low-level ABI between the driver engine and the HD64572 hardware block.
- Risks: there is substantial overlap/duplication among status/command aliases (`DST_*`, `ST_*`, `CMD_*`, `DIR_*`), so tracing code requires care about which naming family is in use.
- Study notes: focus first on `pkt_desc`, `ST_TX_*`/`ST_RX_*`, `DSR_*`, `DIR_*`, `MD0/MD2`, and `IE0_*`; those are the fields exercised directly in the visible C code.
