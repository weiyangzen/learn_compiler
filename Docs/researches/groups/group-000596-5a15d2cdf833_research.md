## `sources/binutils-gdb/sim/bfin/dv-bfin_dmac.c`
Models the Blackfin DMA controller as the parent/router around per-channel DMA devices. The key logic is `bfin_dmac_get_peer()` for resolving a channel’s peripheral/MDMA peer from `pmap`, `bfin_dmac_default_pmap()` for default channel mapping, `bfin_dmac_port_event()` for converting peripheral requests into DMA channel interrupts, and `bfin_dmac_finish()` for selecting hardcoded port/mapping tables by `type` and DMAC index. It depends on the simulator hardware tree (`hw_*`, `sim_hw_io_read_buffer`, `dv_get_bus_num`) and integrates by wiring named peripheral ports to DMA children and then up to the SIC; the main risks are the large hardcoded family tables, unsupported port-muxed channels called out by `XXX`, and abort-heavy behavior on invalid `type`/`pmap` assumptions.

## `sources/binutils-gdb/sim/bfin/dv-bfin_dmac.h`
Small interface header for DMAC users. It exposes `BFIN_DMAC_MDMA_BASE` plus `bfin_dmac_get_peer()` and `bfin_dmac_default_pmap()`, so other DMA-side code can derive peer devices and default peripheral maps. Study note: the real mapping policy lives in the `.c` tables; this header is only the public entrypoint.

## `sources/binutils-gdb/sim/bfin/dv-bfin_ebiu_amc.c`
Implements the async memory controller portion of the EBIU, with family-specific register layouts (`bf50x`, `bf53x`, `bf54x`) over one common struct and callback-selected read/write handlers. The most important behavior is `bfin_ebiu_amc_write_amgctl()`, which detaches/reattaches external banks in simulator core memory using `sim_core_attach/detach`, and `bfin_ebiu_amc_attach_address_callback()`, which records bank slave devices. It integrates external memory/peripheral banks into the address map, but many registers are stubs (`mode`, `fctl`, `mbsctl`, `arbstat`), `mmr_names` is a process-global pointer rather than per-instance state, and the implementation relies on struct layout arithmetic matching MMR layout exactly.

## `sources/binutils-gdb/sim/bfin/dv-bfin_ebiu_amc.h`
Defines only `BFIN_EBIU_AMC_BASE` (`0x20000000`). Its role is purely configuration for the AMC model and any peer code that needs the external async-memory base; all behavior is in the implementation file.

## `sources/binutils-gdb/sim/bfin/dv-bfin_ebiu_ddrc.c`
Provides a simple DDR controller register block with generic 16/32-bit MMR access and a small set of reset defaults in `bfin_ebiu_ddrc_finish()`. It depends on the common MMR helpers and `reg` property attachment flow, but does not model actual DRAM timing, refresh, arbitration, or memory-bank behavior. Risks visible here are that the read-side access-mode check passes `true` to `dv_bfin_mmr_require_16_32()` instead of `false`, and `mmr_names` has a missing comma between `"EBIU_DDRBWC1"` and `"EBIU_DDRBWC2"`, which will collapse those strings and mislabel subsequent offsets.

## `sources/binutils-gdb/sim/bfin/dv-bfin_ebiu_ddrc.h`
Empty public header. Integration is indirect: the `.c` file relies on MMR size/constants from other headers, so this file mainly serves as a module boundary marker.

## `sources/binutils-gdb/sim/bfin/dv-bfin_ebiu_sdc.c`
Models the SDRAM controller register surface, including BF561’s special 32-bit `sdbctl` handling and default SDRAM configuration (`EBE | EBSZ_64 | EBCAW_10`). It integrates as an MMR-only device attached by `reg`, not as a full external SDRAM memory mapper like AMC. The code is mostly a stub: no actual SDRAM bank attach/visibility changes occur, `SRFS`/W1C details are noted as unimplemented, and there is no default invalid-register branch in the read/write switches, so unknown offsets inside the mapped block can silently no-op.

## `sources/binutils-gdb/sim/bfin/dv-bfin_ebiu_sdc.h`
Defines `EBIU_SDBCTL` bit masks such as `EBE`, `EBSZ_*`, and `EBCAW_*`. These constants are used by the SDC model for reset defaults and are the main visible ABI/config surface of this header.

## `sources/binutils-gdb/sim/bfin/dv-bfin_emac.c`
Large EMAC model covering MMRs, MII access to child PHYs, DMA transfers, and optional host networking through `/dev/net/tun`. Important symbols are `mii_read()/mii_write()`, `bfin_emac_dma_read_buffer()` and `_write_buffer()` for RX/TX frame movement, the Linux-TUN setup path, and the `mmr_names` table matching a large register block. It integrates on several fronts: DMA master interaction, attached PHY children, external memory attachment, and optional host TAP networking; key risks are numerous `XXX` limitations (partial DMA, promiscuous/PTP/wakeup gaps), Linux/TUN host dependence, and use of process-global/static state (`dma_tx`, `flop`) that is not instance-safe.

## `sources/binutils-gdb/sim/bfin/dv-bfin_emac.h`
Defines the EMAC control/status bit masks used by the model: `RE`, `TE`, `STABUSY`, `STAOP`, `RXCKS`, `RX_COMP`, `TX_COMP`, and related fields. This header is the symbolic contract for register semantics used throughout `dv-bfin_emac.c`.

## `sources/binutils-gdb/sim/bfin/dv-bfin_eppi.c`
Implements the newer EPPI peripheral mostly as a GUI-backed sink for DMA output rather than a full bidirectional interface. Core behavior is MMR storage plus `bfin_eppi_gui_setup()` and DMA writes routed to `bfin_gui_update()`, while DMA reads are stubbed to `0`. It integrates with `gui.h` for frame output and with the simulator DMA hooks, but RX, timing, interrupts, and most hardware semantics are absent.

## `sources/binutils-gdb/sim/bfin/dv-bfin_eppi.h`
Thin wrapper header that includes `dv-bfin_ppi.h`. Its integration role is to reuse the old-PPI control bit definitions (`PORT_EN`, `PORT_DIR`) for EPPI rather than defining a separate bit namespace here.

## `sources/binutils-gdb/sim/bfin/dv-bfin_evt.c`
Implements the 16-entry core event vector table as a simple MMR-backed `evt[]` array, plus helper APIs used by the core exception controller: `cec_set_evt()`, `cec_get_evt()`, and `cec_get_reset_evt()`. Integration is direct with `dv-bfin_cec.h` and cached CPU device state via `DV_STATE_CACHED`. Risks are minimal but visible: `cec_get_reset_evt()` is hardcoded to `0xef000000` with an `XXX`, and the raw MMR access path assumes the mapped block is correct rather than range-checking indices.

## `sources/binutils-gdb/sim/bfin/dv-bfin_evt.h`
Public prototypes for the EVT helper API. This header is the bridge between the device model and exception/boot code that needs to read or seed vector addresses.

## `sources/binutils-gdb/sim/bfin/dv-bfin_gpio.c`
Legacy GPIO block with data/direction registers, interrupt masks A/B, edge/level polarity control, and bidirectional per-pin ports. The important paths are `bfin_gpio_port_event()` for input sampling and interrupt generation, `bfin_gpio_forward_output()` for pushing output changes to connected devices, and `bfin_gpio_forward_ints()` for asserting the two interrupt outputs. It integrates both as a pin multiplexer surface and as an interrupt source to the SIC; main risks are the pointer-arithmetic trickery used for `*_clear/set/toggle` aliases, plus the usual reliance on exact struct/MMR layout.

## `sources/binutils-gdb/sim/bfin/dv-bfin_gpio.h`
Empty module header. All visible semantics are internal to the `.c` file, so this header mainly exists for consistent module organization.

## `sources/binutils-gdb/sim/bfin/dv-bfin_gpio2.c`
New-style BF54x GPIO model with `fer`, `data`, `dir_set/clear`, `inen`, and `mux`, but much less interrupt logic than the old GPIO block. It exposes bidirectional ports and forwards output changes when software toggles data/dir; input-side `bfin_gpio_port_event()` only accepts events when the pin is input-enabled and in peripheral mode (`fer` set). Risks are that no interrupt controller behavior is modeled, incoming events do not update stored `data`, and the semantics around `fer`/`inen` are easy to misread because the model treats this primarily as a peripheral-pin gateway.

## `sources/binutils-gdb/sim/bfin/dv-bfin_gpio2.h`
Empty module header for the BF54x-style GPIO variant. No public constants or helpers are exposed here.

## `sources/binutils-gdb/sim/bfin/dv-bfin_gptimer.c`
Stub GP timer model exposing only `config`, `counter`, `period`, and `width` as MMRs plus a `stat` output port. It attaches cleanly into the device tree and honors 16/32-bit access widths, but there is no timer scheduling, counting, pulse generation, DMA, or interrupt behavior despite the shared `dv_bfin`-style fields. Study note: this file is mostly register-surface scaffolding.

## `sources/binutils-gdb/sim/bfin/dv-bfin_gptimer.h`
Empty header for the GP timer module. There is no visible public API or bit definition surface here.

## `sources/binutils-gdb/sim/bfin/dv-bfin_jtag.c`
Small JTAG/debug model exposing `DSPID` and `DBGSTAT` through the MMR space, with `dspid` initialized from `bfin_model_get_dspid()`. Integration is limited to debug identification/status reads by core software. The file explicitly states it is mostly a stub and omits the larger scan-chain-visible register set.

## `sources/binutils-gdb/sim/bfin/dv-bfin_jtag.h`
Empty header. All visible JTAG behavior is confined to the implementation file.

## `sources/binutils-gdb/sim/bfin/dv-bfin_mmu.c`
The most substantial model in this group: it implements the MMU/CPLB register banks, DTEST-based indirect L1 SRAM access, simulator option parsing (`mmu-skip-cplbs`), fault logging, implicit-region rules, and exception selection via the CEC. Important symbols are `bfin_mmu_skip_cplbs`, `_mmu_check_addr()`, `mmu_process_fault()`, `mmu_check_cache_addr()`, and the CPLB register arrays/layouts; dependencies include CPU state, simulator environment mode, `dv-bfin_cec.h`, and several architecture constants/macros. Risks are the many approximations called out by `XXX`, the process-global skip flag affecting all CPUs, hardcoded implicit-access rules, and suspicious range expressions like `dtest_data[0] ... dtest_data[2]` even though only two elements exist.

## `sources/binutils-gdb/sim/bfin/dv-bfin_mmu.h`
Public MMU API plus a large set of Blackfin MMU/CPLB/DTEST bit definitions. It also explicitly `#undef PAGE_SIZE` to avoid host-header collisions, which matters because the file then redefines `PAGE_SIZE` as a CPLB field mask. This header is central to exception/memory code because it exports both helpers and register bit semantics.

## `sources/binutils-gdb/sim/bfin/dv-bfin_nfc.c`
Stub NAND flash controller exposing the documented MMRs, W1C `irqstat`, and placeholder DMA hooks. `data_rd` writes set `RD_RDY`, but there is no backing NAND array, command decoder, ECC workflow, or page/buffer state machine. Integration role is therefore limited to satisfying software that probes/configures NFC registers; the risk is that anything beyond shallow register interaction will not behave like hardware.

## `sources/binutils-gdb/sim/bfin/dv-bfin_nfc.h`
Defines NFC status and IRQ bit masks (`NBUSY`, `WB_FULL`, `RD_RDY`, `WR_DONE`, etc.). These are the only visible hardware semantics exported for the NFC model.

## `sources/binutils-gdb/sim/bfin/dv-bfin_otp.c`
Implements a more functional peripheral than many peers: a 0x200-page in-memory OTP store, byte-enable controlled transfer, and control-register-triggered read/write of 128-bit pages. Key routines are `bfin_otp_transfer()`, `bfin_otp_read_page()`, `bfin_otp_write_page()`, and the finish-time preload of unique-ID and part-identification pages based on the `type` property. It integrates as a backing store that ROM/helper code can query, but risks include endianness concerns noted in comments, missing security/write-once/CRC behavior, and use of host pointer values as pseudo-unique chip ID material.

## `sources/binutils-gdb/sim/bfin/dv-bfin_otp.h`
Defines OTP page numbers, part-code encodings for `FPS03`, and control/status bits such as `PAGE_ADDR`, `DO_READ`, `DO_WRITE`, `STATUS_DONE`, and `STATUS_ERR`. This header is the symbolic lookup table that makes the OTP implementation readable.

## `sources/binutils-gdb/sim/bfin/dv-bfin_pfmon.c`
Very small performance monitor model: just `PFCTL`, `PFCNTR0`, and `PFCNTR1` as read/write MMRs. It integrates as a placeholder core peripheral but does not count anything or react to CPU events. Study note: useful only for software that expects the registers to exist.

## `sources/binutils-gdb/sim/bfin/dv-bfin_pfmon.h`
Empty header for the PFMON module. No public constants or helper APIs are exposed.

## `sources/binutils-gdb/sim/bfin/dv-bfin_pint.c`
Pin-interrupt controller skeleton with indirect `mask`, `edge`, and `invert` state plus a very large static port surface for `piq0..31` across eight bmaps. It initializes `assign` by bus number and supports register reads/writes, but `bfin_pint_port_event()` is still `TODO`, so incoming pin activity never drives `request`, `pinstate`, or `latch` behavior. The main integration gap is therefore obvious: the port map exists, but the event path is unfinished.

## `sources/binutils-gdb/sim/bfin/dv-bfin_pint.h`
Empty module header. All meaningful PINT behavior and register semantics are local to the `.c` file.

## `sources/binutils-gdb/sim/bfin/dv-bfin_pll.c`
PLL/VR controller model exposing `pll_ctl`, `pll_div`, `vr_ctl`, `pll_stat`, `pll_lockcnt`, and a synthetic `chipid`. It integrates as a core configuration/identification block and defines a `pll` output port, but there is no downstream clock-tree effect or timing model. Risk/study note: `bfin_pll_finish()` sets one batch of defaults and then immediately overwrites them with a second “slow it down” batch, so the first batch is effectively dead initialization.

## `sources/binutils-gdb/sim/bfin/dv-bfin_pll.h`
Empty module header. The PLL model exports no symbolic bit definitions here.

## `sources/binutils-gdb/sim/bfin/dv-bfin_ppi.c`
Old-style PPI model, similar to EPPI, focused on GUI-backed transmit/display output rather than a full data-capture engine. The important paths are `bfin_ppi_gui_setup()` to dimension the display from `count/frame/control` and DMA writes forwarded to `bfin_gui_update()`, while DMA reads are stubbed. It integrates with the GUI subsystem and DMA infrastructure; risks are limited hardware fidelity, especially for RX, timing, FIFO, and interrupt behavior.

## `sources/binutils-gdb/sim/bfin/dv-bfin_ppi.h`
Defines the minimal control bits used by both PPI and EPPI: `PORT_EN` and `PORT_DIR`. This small header is the shared symbolic interface for the parallel-port models.

## `sources/binutils-gdb/sim/bfin/dv-bfin_rtc.c`
RTC model backed by host wall-clock time rather than a simulated clock domain. `RTC_STAT` is synthesized from `time()`/`localtime()` on each read, while write handlers for alarm/interrupt/prescaler registers are largely placeholders. Integration is therefore useful for software that expects readable time registers, but the model is nondeterministic, host-timezone-sensitive, and does not implement scheduled alarms or realistic interrupt delivery.

## `sources/binutils-gdb/sim/bfin/dv-bfin_rtc.h`
Empty module header. No symbolic RTC register fields are exported here.

## `sources/binutils-gdb/sim/bfin/dv-bfin_sic.c`
Complex family-specific system interrupt controller with multiple register layouts, per-family I/O handlers, big static port maps, and forwarding logic from system interrupt inputs to CEC IVG outputs. The central mechanism is `bfin_sic_forward_interrupts()`, which applies `isr & imask`, decodes 4-bit IAR routing fields, and raises `ivg7..ivg15` ports; `bfin_sic_finish()` selects family behavior and seeds default IAR/IWR values by `type`. It is a key integration hub between peripherals and the core exception controller, but many behaviors are intentionally incomplete (software reset, wakeup logic, many writes), several defaults are marked `XXX`, and `bfin_sic_54x_port_event()` appears buggy because indices 1 and 2 also update `isr0` instead of `isr1`/`isr2`.

## `sources/binutils-gdb/sim/bfin/dv-bfin_sic.h`
Empty module header. All visible SIC semantics are private to the implementation.

## `sources/binutils-gdb/sim/bfin/dv-bfin_spi.c`
Stub SPI controller with a small amount of status behavior layered over a register block. The notable logic is that writes to `TDBR` can set `RXS/TXS` when `SPE` is enabled in `TDBR_CORE` mode, and reads from `RDBR` can clear flags in `RDBR_CORE`; otherwise most registers are simple storage. Integration is limited to MMR/DMA presence and a `stat` port, with no external device, serial shift, or FIFO modeling.

## `sources/binutils-gdb/sim/bfin/dv-bfin_spi.h`
Defines SPI control and status bit masks such as `TIMOD`, `SPE`, `RXS`, `TXS`, `SPIF`, and `TXCOL`. This is the symbolic interface consumed by the stub SPI model.

## `sources/binutils-gdb/sim/bfin/dv-bfin_trace.c`
Implements the Blackfin trace buffer with an extended software depth, circular storage of `{src,dst}` branch pairs, destructive readout through `TBUF`, and optional one/two-level compression. `bfin_trace_queue()` is the key integration point: it is called from CPU-side execution flow, checks `TBUFPWR/TBUFEN/TBUFOVF`, filters some contexts, and can raise `VEC_OVFLOW` through the CEC. Risks are mostly semantic fidelity: the model intentionally extends hardware depth, uses a subtle `mid` state for two-word readback, and is explicitly non-reentrant.

## `sources/binutils-gdb/sim/bfin/dv-bfin_trace.h`
Exports the trace-control bit definitions and `bfin_trace_queue()`. This header is the public CPU/device integration surface for branch-trace capture.

## `sources/binutils-gdb/sim/bfin/dv-bfin_twi.c`
Stub TWI/I2C-like controller exposing the register block and reducing FIFO state to two scalar fields (`xmt_fifo`, `rcv_fifo`). It supports W1C status bits and basic MMR reads/writes, but there is no actual bus transaction engine, attached slave interaction, or DMA/event scheduling. Integration value is mostly for register probing and light software initialization paths.

## `sources/binutils-gdb/sim/bfin/dv-bfin_twi.h`
Defines `TWI_MASTER_STAT` bits like `MPROG`, `LOSTARB`, `ANAK`, `DNAK`, and `BUSBUSY`. These masks are the main public semantics used by the TWI model.

## `sources/binutils-gdb/sim/bfin/dv-bfin_uart.c`
Old-style UART model with DLAB aliasing, host I/O backend via `dv-sockser` or stdin/stdout fallback, DMA helpers, and polling-based RX interrupt scheduling. Important functions are `bfin_uart_get_next_byte()`, `bfin_uart_get_status()`, `bfin_uart_write_buffer()/read_buffer()`, and `bfin_uart_reschedule()`, which are also reused by the UART2 variant. It integrates deeply with simulator I/O and DMA while exposing tx/rx/stat ports; risks are the lack of FIFO modeling, approximate destructive-register semantics, and host-environment-dependent timing/behavior.

## `sources/binutils-gdb/sim/bfin/dv-bfin_uart.h`
Public helper/API header for the UART implementation family. It exposes shared routines used by both UART variants and defines the visible bit masks for `LCR`, `LSR`, `IER`, and `MCR`, including `DLAB`, `ERBFI`, `ETBEI`, and `LOOP_ENA`.

## `sources/binutils-gdb/sim/bfin/dv-bfin_uart2.c`
New-style UART variant that reuses the old UART helper/backend logic but maps it onto a different MMR layout with `ier_set`, `ier_clear`, dedicated `thr`, and dedicated `rbr`. Integration is intentionally shared with `dv-bfin_uart.h`: DMA read/write and host I/O behavior are the same, and the internal struct layout is kept compatible. Risks are therefore the same fidelity gaps as the old UART, plus some variant-specific simplifications such as reduced MSR/LSR semantics and no FIFO modeling.

## `sources/binutils-gdb/sim/bfin/dv-bfin_uart2.h`
Small variant header that includes the shared UART API/bit definitions and adds `SCTS` for the new-style `UART_MSR`. Its role is to extend, not replace, the base UART interface.
