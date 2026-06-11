## `sources/bpf-next/drivers/i2c/busses/i2c-at91-core.c`
- Purpose: common AT91 TWI platform-driver glue. It provides raw MMIO helpers, interrupt save/restore, bus reset/init, SoC capability tables, probe/remove, and runtime/system PM hooks.
- Important symbols/config: `at91_twi_read/write()`, `at91_init_twi_bus()`, `at91_twi_get_driver_data()`, per-SoC `at91_twi_pdata` feature flags (`has_unre_flag`, `has_alt_cmd`, filter/hold/clear support), `platform_device_id` and `of_device_id` tables, `AUTOSUSPEND_TIMEOUT`.
- Dependencies/integration: depends on [i2c-at91.h] types/macros plus master/slave probe+init entry points; integrates clock enablement, `i2c_detect_slave_mode()`, `i2c_add_numbered_adapter()`, PM runtime, pinctrl sleep/default switching, and DT matching.
- Risks/study notes: probe behavior diverges early on `slave_detected`; suspend/resume fully reinitializes hardware with `at91_init_twi_bus()`, so register state is not preserved; `has_clear_cmd=false` on `sama5d2` is a hard-coded erratum workaround worth tracing through recovery paths.

## `sources/bpf-next/drivers/i2c/busses/i2c-at91-master.c`
- Purpose: AT91 master-mode engine, including clock/filter programming, IRQ-driven transfers, DMA offload, optional FIFO/alt-command usage, and bus recovery setup.
- Important symbols/config: `at91_calc_twi_clock()`, `at91_do_twi_transfer()`, `at91_twi_xfer()`, `atmel_twi_interrupt()`, DMA helpers/callbacks, `at91_twi_quirks`, DT properties `atmel,fifo-size`, `i2c-digital-filter`, `i2c-analog-filter`, and alt-command limit `AT91_I2C_MAX_ALT_CMD_DATA_SIZE`.
- Dependencies/integration: uses generic I2C core timing parsing (`i2c_parse_fw_timings`), runtime PM from core, DMAEngine channels `"tx"`/`"rx"`, bus recovery via CLEAR command or pinctrl-backed GPIO recovery, and the shared device state from [i2c-at91.h].
- Risks/study notes: large comment blocks document real HW races around `TXCOMP`, `NACK`, DMA, and stop timing; read DMA intentionally leaves the last two bytes to CPU unless alt-command mode is active; error handling flushes DMA/FIFO/LOCK then calls `i2c_recover_bus()`, so recovery semantics depend on SoC feature flags.

## `sources/bpf-next/drivers/i2c/busses/i2c-at91-slave.c`
- Purpose: optional AT91 slave-mode support behind `CONFIG_I2C_AT91_SLAVE_EXPERIMENTAL`, implementing IRQ-driven `i2c_slave_event()` callbacks and adapter slave registration.
- Important symbols/config: `atmel_twi_interrupt_slave()`, `at91_reg_slave()`, `at91_unreg_slave()`, `at91_init_twi_bus_slave()`, algorithm `at91_twi_algorithm_slave`, use of `dev->smr`/`dev->slave`.
- Dependencies/integration: plugs into the shared core probe path via `at91_twi_probe_slave()` and shared `at91_init_twi_bus()` reset flow; relies on runtime PM to keep the clock on while registered as a slave.
- Risks/study notes: only 7-bit slave addresses are accepted (`I2C_CLIENT_TEN` rejected); slave state is minimal and relies on hardware `SVACC`/`EOSACC` sequencing; unregister resets the controller, so any in-flight host interaction is forcibly dropped.

## `sources/bpf-next/drivers/i2c/busses/i2c-at91.h`
- Purpose: shared AT91 TWI ABI for the driver split. It defines register layout, bitfields, feature/capability structs, DMA state, and the main `at91_twi_dev`.
- Important symbols/config: register offsets/bits for CR/MMR/SMR/CWGR/SR/FIFO/FILTR/ACR/VER; tunables `AT91_I2C_TIMEOUT`, `AT91_I2C_DMA_THRESHOLD`, `AUTOSUSPEND_TIMEOUT`, `AT91_I2C_MAX_ALT_CMD_DATA_SIZE`; structs `at91_twi_pdata`, `at91_twi_dma`, `at91_twi_dev`.
- Dependencies/integration: consumed by core/master/slave translation units; `CONFIG_I2C_AT91_SLAVE_EXPERIMENTAL` changes both struct layout (`smr`, `slave`) and available probe/init entry points.
- Risks/study notes: `at91_twi_dev` is the cross-file contract, so fields such as `use_alt_cmd`, `recv_len_abort`, `transfer_status`, and DMA flags are statefully shared across ISR and transfer code; header-level feature flags directly gate errata handling.

## `sources/bpf-next/drivers/i2c/busses/i2c-au1550.c`
- Purpose: Alchemy Au1550 PSC-based I2C/SMBus adapter in PIO mode, implemented as direct register polling with simple adapter registration.
- Important symbols/config: low-level `WR/RD`, wait helpers (`wait_xfer_done`, `wait_ack`, `wait_controller_done`), transfer primitives (`do_address`, `i2c_read`, `i2c_write`), `i2c_au1550_setup()` timing/init, `xfer_timeout=200`.
- Dependencies/integration: depends on Au1xxx PSC register definitions from arch headers; exposes a numbered adapter with `algo_data=priv`; suspend/resume just re-run PSC disable/setup.
- Risks/study notes: this is effectively busy-wait microsecond polling everywhere, with no IRQ/DMA path; comments explicitly note SMBus is emulated in software and hardware understanding is limited; timing constants are baked into setup rather than DT-driven.

## `sources/bpf-next/drivers/i2c/busses/i2c-axxia.c`
- Purpose: LSI Axxia API2C controller driver supporting master transfers, a special 2-message sequence mode, bus recovery by GPIO-style SCL toggling, and optional slave mode.
- Important symbols/config: `axxia_i2c_init()`, `axxia_i2c_xfer_seq()`, `axxia_i2c_xfer_msg()`, ISR `axxia_i2c_isr()`, FIFO helpers, wait-timer programming, quirks `.max_read_len/.max_write_len = 255`, `SEQ_LEN=2`, `FIFO_SIZE=8`.
- Dependencies/integration: uses a real input clock (`i2c_clk`), DT `clock-frequency`, `i2c_generic_scl_recovery`, `i2c_slave_event()`, and standard I2C core address helpers for 7/10-bit addressing.
- Risks/study notes: controller limit of 255 bytes is enforced through adapter quirks and comments; timeout/error recovery often reinitializes the block and may call `i2c_recover_bus()`; sequence mode is a hardware-specific fast path only for write-then-read to the same address.

## `sources/bpf-next/drivers/i2c/busses/i2c-bcm-iproc.c`
- Purpose: Broadcom iProc I2C driver with master FIFO-based transfers, optional slave mode, optional indirect IDM access for NIC variants, IRQ or polling completion, and suspend/resume handling.
- Important symbols/config: large register map, `bcm_iproc_i2c_xfer_internal()`, `bcm_iproc_i2c_xfer_wait()`, `bcm_iproc_i2c_check_status()`, slave init/ISR/tasklet path, `M_TX_RX_FIFO_SIZE=64`, `M_RX_MAX_READ_LEN=255`, DT `clock-frequency`, NIC-only `brcm,ape-hsls-addr-mask`.
- Dependencies/integration: integrates with OF match data to distinguish `IPROC_I2C` vs `IPROC_I2C_NIC`; exposes slave support unless NIC disables `reg_slave/unreg_slave`; uses completion + IRQ if present, else explicit polling.
- Risks/study notes: slave receive path is deferred to a tasklet to cap interrupt work; `bcm_iproc_algo` is mutated at probe time for NIC devices, so behavior depends on match path; master and slave interrupt masks share a single register bank, making ordering/cleanup important.

## `sources/bpf-next/drivers/i2c/busses/i2c-bcm-kona.c`
- Purpose: Broadcom Kona I2C adapter using explicit controller commands, byte/FIFO transfers, optional high-speed mode handshaking, and clock-rate switching on a single external clock.
- Important symbols/config: command helpers `bcm_kona_send_i2c_cmd()`, FIFO read/write helpers, address phase helper `bcm_kona_i2c_do_addr()`, timing tables `std_cfg_table`/`hs_cfg_table`, supported `clock-frequency` values 100k/400k/1M/3.4M.
- Dependencies/integration: requires an external clock via `clk_set_rate()` and changes it dynamically when switching HS/std; exposes `I2C_FUNC_NOSTART` and 10-bit addressing; probe programs timing, IRQ, and controller idle state.
- Risks/study notes: transfer path power-cycles pad output and clocks on every xfer; HS mode is a protocol handshake plus clock retune, so failures can happen mid-transaction; many operations are strictly serialized through `wait_if_busy()` and completion waits.

## `sources/bpf-next/drivers/i2c/busses/i2c-bcm2835.c`
- Purpose: BCM2835/BCM2711 adapter with interrupt-driven FIFO transfers and an internal clock-divider provider used to program bus rate from a parent clock.
- Important symbols/config: custom clk wrapper `clk_bcm2835_i2c`, transfer helpers `bcm2835_fill_txfifo()`/`bcm2835_drain_rxfifo()`, repeated-start sequencing via `TXW` interrupt in `bcm2835_i2c_start_transfer()`, quirk `I2C_AQ_NO_CLK_STRETCH` for bcm2835.
- Dependencies/integration: registers a child divider clock tied to the controller MMIO, claims exclusive bus rate with `clk_set_rate_exclusive()`, uses OF `clock-frequency`, and assigns per-compatible quirks through `of_device_get_match_data()`.
- Risks/study notes: only one read message is supported and it must be last; ISR treats leftover RX data or remaining length as a software length error (`BCM2835_I2C_S_LEN`); comments document a repeated-start workaround tied to hardware state-machine behavior.

## `sources/bpf-next/drivers/i2c/busses/i2c-brcmstb.c`
- Purpose: Broadcom STB/peripheral BSC adapter with chunked transfers through a small register window, interrupt or polling completion, optional atomic xfer path, and SoC-specific data register sizing.
- Important symbols/config: cached pseudo-register map `struct bsc_regs`, chunk helper `brcmstb_i2c_xfer_bsc_data()`, start/stop condition control in `brcmstb_set_i2c_start_stop()`, bus-speed table `bsc_clk[]`, `xfer_atomic` support, special `bcm2711_release_bsc()`.
- Dependencies/integration: supports three OF compatibles with different data register sizes and an HDMI-specific auto-I2C release path; exposes `I2C_FUNC_PROTOCOL_MANGLING`/`I2C_FUNC_NOSTART`; can run without IRQ by polling `iic_enable`.
- Risks/study notes: effective transfer size is `N_DATA_REGS * data_regsz`, so message chunking semantics differ between STB and peripheral variants; cached `bsc_regmap` fields are written back manually, so stale state handling matters; atomic mode disables IRQ and reuses the same logic in polling mode.

## `sources/bpf-next/drivers/i2c/busses/i2c-cadence.c`
- Purpose: Cadence I2C controller driver with master mode, optional slave mode, runtime PM, reset handling, clock-change notifier support, transfer-size auto-detection, and special workarounds for HOLD-bit errata.
- Important symbols/config: `cdns_i2c_init()`, `cdns_i2c_master_common_xfer()`, `cdns_i2c_process_msg()`, `cdns_i2c_mrecv()/msend()`, `cdns_i2c_calc_divs()/setclk()`, slave-mode helpers under `CONFIG_I2C_SLAVE`, quirk `CDNS_I2C_BROKEN_HOLD_BIT` for `cdns,i2c-r1p10`.
- Dependencies/integration: combines MMIO, runtime/system PM, `reset_control`, `clk_notifier`, optional pinctrl-backed bus recovery, OF `clock-frequency` and `fifo-depth`, and I2C core slave callbacks.
- Risks/study notes: large receive transfers rely on rewriting `XFER_SIZE` before it reaches zero; broken-HOLD hardware forbids repeated-start after a receive message and disables atomic xfers; atomic and threaded paths are separate enough that both need review when debugging transfer bugs.

## `sources/bpf-next/drivers/i2c/busses/i2c-cbus-gpio.c`
- Purpose: GPIO bit-banged CBUS adapter for Nokia tablets, exposing only SMBus word read/write over a proprietary 3-bit-address/5-bit-register serial format.
- Important symbols/config: `cbus_send_bit/data()`, `cbus_receive_bit/word()`, `cbus_transfer()`, constants `CBUS_ADDR_BITS=3`, `CBUS_REG_BITS=5`, three GPIOs `clk/dat/sel`.
- Dependencies/integration: uses three unnamed GPIO descriptors from the platform device and exports a numbered `i2c_adapter` whose algorithm only implements `smbus_xfer`/`smbus_xfer_atomic`.
- Risks/study notes: transfer is protected with `spin_lock_irqsave()` and directly flips GPIO directions/values, so latency assumptions are tight; only `I2C_SMBUS_WORD_DATA` is accepted, everything else is `-EINVAL`; end-of-transfer sequencing is fully custom, not standard I2C.

## `sources/bpf-next/drivers/i2c/busses/i2c-ccgx-ucsi.c`
- Purpose: tiny helper that instantiates a `ccgx-ucsi` I2C client device on an existing adapter.
- Important symbols/config: exported `i2c_new_ccgx_ucsi()`, fixed `info.type="ccgx-ucsi"`, fixed address `0x08`, optional `irq` and `software_node`.
- Dependencies/integration: meant for other kernel code to call, not a standalone adapter driver; wraps `i2c_new_client_device()` and exports GPL symbol visibility.
- Risks/study notes: no validation beyond what `i2c_new_client_device()` does; address and modalias are hard-coded ABI for users of this helper.

## `sources/bpf-next/drivers/i2c/busses/i2c-ccgx-ucsi.h`
- Purpose: public header for the CCGx UCSI instantiation helper.
- Important symbols/config: forward declarations for `i2c_adapter`, `i2c_client`, `software_node`, and prototype for `i2c_new_ccgx_ucsi()`.
- Dependencies/integration: intended to be included by other drivers needing to spawn the helper-created client.
- Risks/study notes: no additional ABI beyond the single constructor; include guard name is local and simple.

## `sources/bpf-next/drivers/i2c/busses/i2c-cgbc.c`
- Purpose: Congatec board-controller-backed I2C bus driver that proxies I2C commands through an MFD command channel instead of direct MMIO.
- Important symbols/config: frequency encoding helpers, state machine `enum cgbc_i2c_state`, command builder `cgbc_i2c_xfer_to_cmd()`, transfer loop `cgbc_i2c_xfer_msg()/xfer()`, bus IDs `0` and `4`, read/write chunk limits `31/32` bytes.
- Dependencies/integration: depends on `struct cgbc_device_data` and `cgbc_command()` from the MFD layer; creates two numbered adapters from static templates; frequency comes from controller command protocol, not standard clocks.
- Risks/study notes: large messages are manually split and statefully resumed with `pos`; repeated-start behavior is synthesized by command flags and state transitions, especially when switching from write to read; timeout logic is outer-loop jiffies-based plus per-read polling based on calculated bus frequency.

## `sources/bpf-next/drivers/i2c/busses/i2c-cht-wc.c`
- Purpose: Intel Cherry Trail Whiskey Cove PMIC-integrated SMBus byte adapter plus nested IRQ-chip plumbing for the single external charger client behind it.
- Important symbols/config: adapter xfer `cht_wc_i2c_adap_smbus_xfer()`, threaded IRQ handler `cht_wc_i2c_adap_thread_handler()`, custom `i2c_lock_operations` to force lockdep depth 1, simple irqchip for client IRQ masking, model-specific `i2c_board_info` and `software_node` tables for charger ICs.
- Dependencies/integration: built on a parent PMIC `regmap`; probe instantiates one downstream charger client depending on `pmic->cht_wc_model`; uses an IRQ domain with one child IRQ and forwards events via `generic_handle_irq_safe()`.
- Risks/study notes: controller only supports SMBus byte data; adapter and client IRQ share the same PMIC interrupt source, so handler ordering and masking are delicate; probe-time board info is mutable (`board_info->irq` is assigned), which is fine here but notable for static data review.

## `sources/bpf-next/drivers/i2c/busses/i2c-cp2615.c`
- Purpose: USB-to-I2C adapter for Silicon Labs CP2615 using its bulk-endpoint I/O protocol rather than a standard USB class.
- Important symbols/config: IOP message structs/enums, `cp2615_check_iop()`, `cp2615_i2c_send()/recv()`, `cp2615_check_status()`, fixed USB interface/altsetting/endpoints, max payload-derived I2C size `MAX_I2C_SIZE`.
- Dependencies/integration: binds as a USB driver on interface 1, altsetting 2, verifies IOP support by accessory-info exchange, then registers an `i2c_adapter` with quirks forbidding zero-length and repeated-start combined transfers.
- Risks/study notes: transfer tag is hard-coded to `0xdd`, so concurrency assumptions rely on serialized I2C core use; hardware/protocol limits mean combined write-then-read has no repeated START; part ID A01 is accepted but explicitly warned as having errata.
