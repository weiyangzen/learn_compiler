## `sources/bpf-next/drivers/i2c/busses/i2c-rcar.c`
- Purpose/integration: Renesas R-Car platform I2C master/slave driver registered as a numbered `platform_driver`; supports Gen1-Gen4 variants, bus recovery, optional Host Notify slave device, runtime PM, and per-transfer reset on Gen3+.
- Important symbols/config: `struct rcar_i2c_priv` centralizes adapter/DMA/reset/slave state; transfer flow is `rcar_i2c_first_msg()` -> `rcar_i2c_prepare_msg()` -> `rcar_i2c_irq_send()/recv()`; clocking splits between legacy `ICCCR` programming and Gen3+ `ICCCR2/ICMPR/ICHPR/ICLPR/ICFBSCR`; DT `compatible`, `multi-master`, and `smbus` flags alter PM and functionality.
- Risks/study notes: driver is explicitly lock-free in IRQ context because Gen2 hardware races on phase changes; DMA is constrained (`RCAR_MIN_DMA_LEN`, RXDMA forbidden after one RX on Gen3+ via `ID_P_NO_RXDMA`); study `flags` lifecycle (`ID_*`) and the different Gen2 vs Gen3 IRQ entry ordering, because START/STOP clearing order is hardware-sensitive.

## `sources/bpf-next/drivers/i2c/busses/i2c-riic.c`
- Purpose/integration: Renesas RIIC controller driver implementing a chained-interrupt state machine around `TIE/TEIE/RIE/STOP/NAK`, exposed as a standard `i2c_adapter` with runtime PM autosuspend and system suspend/resume handling.
- Important symbols/config: `struct riic_dev` tracks current message/completion/error; register layout is abstracted through `struct riic_of_data` and per-SoC `regs`/`irqs` tables, so the same logic supports RZ/A, RZ/V2H, and RZ/T2H variants; `riic_init_hw()` computes bus timing from `i2c_timings` plus `fast_mode_plus` capability.
- Risks/study notes: transfer correctness depends on ISR choreography (`riic_tdre_isr`, `riic_rdrf_isr`, `riic_tend_isr`, `riic_stop_isr`) and careful ACK/NACK timing via `ICMR3_ACKBT`; combined EEI interrupt handling on RZ/T2H changes event routing; there is no slave mode here, and timeout/error recovery is mostly “complete current message and stop”.

## `sources/bpf-next/drivers/i2c/busses/i2c-rk3x.c`
- Purpose/integration: Rockchip RK3xxx I2C master driver with interrupt-driven and atomic polling transfer paths, plus SoC-specific timing calculation and optional GRF mux programming to switch controllers into the newer interface mode.
- Important symbols/config: `struct rk3x_i2c` carries transfer state and a spinlock-protected state machine (`STATE_START/READ/WRITE/STOP`); `rk3x_i2c_setup()` can collapse a short write followed by read into hardware-assisted register read mode using `MRXADDR/MRXRADDR`; timing comes from `rk3x_i2c_v0_calc_timings()` or `rk3x_i2c_v1_calc_timings()` chosen by `soc_data`.
- Risks/study notes: repeated start is emulated by resetting internal controller state rather than real hardware repeated-start support; clock notifier handling rewrites dividers around rate changes and can reject new clock rates; review IRQ handlers and timeout fallback in `rk3x_i2c_xfer_common()` because errors force manual STOP without waiting for an interrupt.

## `sources/bpf-next/drivers/i2c/busses/i2c-robotfuzz-osif.c`
- Purpose/integration: very small USB-to-I2C bridge driver for RobotFuzz OSIF, mapping each I2C message to vendor control transfers and exposing a normal `i2c_adapter`.
- Important symbols/config: commands are fixed vendor requests (`OSIFI2C_READ/WRITE/STOP/STATUS/SET_BIT_RATE`); `osif_xfer()` sends one USB transaction per I2C message and always issues `STOP` after each message; adapter quirks forbid zero-length reads to avoid invalid `usb_control_msg()` calls.
- Risks/study notes: no combined-message semantics beyond sequential messages with mandatory STOP, so repeated-start style transactions depend entirely on device firmware and are effectively unsupported here; probe hardcodes a 100 kHz divisor via `OSIFI2C_SET_BIT_RATE`; `i2c_add_adapter()` return value is ignored, which is a visible robustness gap.

## `sources/bpf-next/drivers/i2c/busses/i2c-rtl9300.c`
- Purpose/integration: Realtek RTL9300/9310/9607 SMBus controller driver, exposed as one adapter per child DT node/channel and internally multiplexing SDA lines behind a shared controller.
- Important symbols/config: `struct rtl9300_i2c_drv_data` abstracts per-SoC register fields, SCL selection, clock configuration, max channel count, and max data length; only `smbus_xfer` is implemented, with transfers normalized through `struct rtl9300_i2c_xfer`; channel configuration comes from child `reg` and `clock-frequency`.
- Risks/study notes: functionality is SMBus-only, max payload is hardware-limited (`16` bytes on RTL93xx, `4` on RTL9607), and transfers are serialized under a mutex guard; block lengths come directly from `union i2c_smbus_data` and should be read alongside `prepare_xfer()` bounds checks; `rtl9300_i2c_select_scl()` ignores its `scl` argument, so study SoC assumptions before extending multi-SCL support.

## `sources/bpf-next/drivers/i2c/busses/i2c-rzv2m.c`
- Purpose/integration: Renesas RZ/V2M I2C master driver using one interrupt/completion per byte phase, with runtime PM and shared reset deassertion at probe.
- Important symbols/config: timing is precomputed into `IICB0WL/IICB0WH` by `rzv2m_i2c_clock_calculate()` from DT `i2c_timings`; message flow is explicit start -> address -> bytewise send/receive -> optional stop; functionality includes 10-bit addressing but excludes SMBus quick.
- Risks/study notes: bus speed support is strict: only exact standard-mode and fast-mode are accepted; read path toggles `SLWT/SLAC` differently for the last byte, so last-byte handling is the critical place to study; error recovery is simplistic, using STOP on NACK and full reinit on other errors.

## `sources/bpf-next/drivers/i2c/busses/i2c-s3c2410.c`
- Purpose/integration: Samsung S3C24xx legacy I2C controller driver supporting IRQ, polling, and atomic transfer modes, with platform-data or DT configuration and several hardware-specific quirks.
- Important symbols/config: `struct s3c24xx_i2c` stores current multi-message state and quirk flags like `QUIRK_HDMIPHY`, `QUIRK_POLL`, and `QUIRK_ATOMIC`; `i2c_s3c_irq_nextbyte()` is the main state machine for `STATE_START/READ/WRITE/STOP`; clock setup is derived from `s3c24xx_i2c_clockrate()` and optional `S3C2440_IICLC` SDA delay programming.
- Risks/study notes: STOP behavior is special on HDMIPHY, where the driver disables pin driving instead of generating a normal STOP; the controller mutates message progress in place and has special handling for `I2C_M_RECV_LEN`, `I2C_M_NOSTART`, and protocol mangling; suspend/resume also preserves Exynos sysreg mux state, which is easy to miss when tracing integration.

## `sources/bpf-next/drivers/i2c/busses/i2c-scmi.c`
- Purpose/integration: ACPI SMBus CMI adapter driver that exposes firmware-provided SMBus methods as a Linux `i2c_adapter`, without touching hardware registers directly.
- Important symbols/config: `struct acpi_smbus_cmi` tracks ACPI handle, method naming variant, and capability bits; transaction entry point `acpi_smbus_cmi_access()` maps Linux SMBus operations to ACPI methods `_SBR/_SBW` plus `_SBI` capability discovery; alternate IBM firmware names without leading underscores are supported.
- Risks/study notes: all behavior depends on ACPI package formats and firmware return semantics, with limited validation beyond object-type checks; only SMBus operations are supported, not raw I2C; capability probing is namespace-walk based, so missing or malformed methods fail late at runtime rather than at compile time.

## `sources/bpf-next/drivers/i2c/busses/i2c-sh7760.c`
- Purpose/integration: older SH7760 I2C master driver using FIFO-backed MMIO registers, interrupt-driven completions, and board/platform data for target bus speed.
- Important symbols/config: `struct cami2c` holds adapter/message/completion/status; `sh7760_i2c_msend()` and `sh7760_i2c_mrecv()` program FIFO thresholds and kick transfers, while `sh7760_i2c_irq()` handles NACK/arbitration/STOP plus FIFO movement; `calc_CCR()` derives the clock divider from the peripheral clock.
- Risks/study notes: the driver mutates `msg->len` and advances `msg->buf` directly during transfer, which matters when reasoning about retries and caller-visible state; NACK handling is explicitly described as fragile and delay-sensitive; resource management is old-style (`request_mem_region`, `ioremap`, `request_irq`) and master/slave blocks are reset manually after transfers.

## `sources/bpf-next/drivers/i2c/busses/i2c-sh_mobile.c`
- Purpose/integration: SuperH Mobile / Renesas mobile I2C controller driver with an explicit byte-level operation state machine, optional DMA for payload movement, DT-based timing selection, and runtime PM per transfer.
- Important symbols/config: `struct sh_mobile_i2c_data` tracks adapter, timing registers, DMA state, and current message position; the transfer engine is encoded through `enum sh_mobile_i2c_op` and `i2c_op()`, with ISR branches `sh_mobile_i2c_isr_tx()` and `sh_mobile_i2c_isr_rx()`; DT match data selects `clks_per_count` and setup paths, including the `r8a7740` pad-reset workaround.
- Risks/study notes: interrupt and DMA interplay is delicate, especially the “preface” bytes before DMA takes over and `stop_after_dma` completion simulation; atomic transfers do busy polling instead of sleeping, so `pd->sr` and `SW_DONE` are central to understanding termination; bus semantics depend on `send_stop` and `I2C_M_STOP`, not just message count.

## `sources/bpf-next/drivers/i2c/busses/i2c-sibyte.c`
- Purpose/integration: minimal SiByte board SMBus driver registering two fixed adapters at static CSR base addresses during module init.
- Important symbols/config: `struct i2c_algo_sibyte_data` identifies bus number and CSR base; `smbus_xfer()` programs Broadcom-specific SMBus start/data registers for QUICK/BYTE/BYTE_DATA/WORD_DATA; module init hardcodes bus 0 to 100 kHz and bus 1 to 400 kHz.
- Risks/study notes: this is SMBus-only and board-specific, with no device discovery, DT, PCI, or PM integration; several busy waits have no timeout beyond the transaction-level polling, so hangs are possible if hardware status bits stop progressing; integration is effectively legacy arch code through `asm/sibyte/*` register definitions.

## `sources/bpf-next/drivers/i2c/busses/i2c-simtec.c`
- Purpose/integration: generic Simtec platform I2C adapter implemented entirely with `i2c-algo-bit`, exposing a bit-banged bus over a tiny MMIO control register.
- Important symbols/config: `simtec_i2c_setsda/setscl/getsda/getscl` map logical line changes onto command/status bits in one byte-wide register; probe sets up `struct i2c_algo_bit_data` with fixed `udelay = 20` and `timeout = HZ`; adapter creation is delegated to `i2c_bit_add_bus()`.
- Risks/study notes: timing and bus behavior are software-driven, so performance is low and clock stretching support is limited to what the generic bit algorithm can infer from `getscl`; there is no PM, interrupting, or bus recovery customization; resource handling is older manual MMIO reservation/mapping.

## `sources/bpf-next/drivers/i2c/busses/i2c-sis5595.c`
- Purpose/integration: SiS5595-era SMBus host driver that finds controller registers through PCI/ACPI config space, registers a single global adapter, and deliberately returns `-ENODEV` from PCI probe after setup so other drivers can still bind the PCI device.
- Important symbols/config: `sis5595_setup()` handles blacklist filtering, ACPI base discovery, optional `force_addr`, ACPI enable, and I/O region reservation; `sis5595_access()` maps Linux SMBus ops onto indexed I/O registers and `sis5595_transaction()` handles timeout/collision/error reset logic; module state is global (`sis5595_base`, `sis5595_pdev`, singleton adapter).
- Risks/study notes: block transfers are not implemented, the lifetime model is unusual because the PCI driver never really claims the device, and ACPI index/data register usage may conflict with firmware; review blacklist logic carefully since several incompatible SiS chips expose the same PCI ID; this code is very legacy and intentionally singleton-scoped.

## `sources/bpf-next/drivers/i2c/busses/i2c-sis630.c`
- Purpose/integration: SMBus host driver for SiS630/730/760/964 families, using PCI to discover an ACPI I/O window and then exposing one global adapter with optional fast clock selection.
- Important symbols/config: `sis630_setup()` enables ACPI via PCI config and chooses the SMBus register offset (`+0x80` or `+0xE0` on 760/964); normal transactions go through `sis630_transaction_*()`, while `sis630_block_data()` implements chunked block I/O in 8-byte segments using `BYTE_DONE_STS`; module params `high_clock` and `force` change host clocking and unsupported-device admission.
- Risks/study notes: `force` is explicitly dangerous, all controller state is global/singleton, and hardware differences are papered over with a few offset/bit assumptions; block mode is the most complex path and worth studying separately from word/byte transactions; timeout and collision recovery are shallow and rely on register poking rather than full controller reset.

## `sources/bpf-next/drivers/i2c/busses/i2c-sis96x.c`
- Purpose/integration: SiS96x SMBus PCI driver for one controller, using BAR-discovered I/O registers and exporting a standard SMBus adapter.
- Important symbols/config: `sis96x_transaction()` implements host-busy checking, “kill” recovery, fast host clock setup, sticky-status clearing, and timeout/error decoding; `sis96x_access()` supports QUICK/BYTE/BYTE_DATA/WORD_DATA/PROC_CALL and converts them to register writes plus `sis96x_transaction()`; probe validates PCI class and claims a fixed-size I/O window.
- Risks/study notes: the file explicitly notes incomplete vendor documentation and dependence on an external PCI quirk for discovery, so hardware assumptions are fragile; only one device is supported globally; there is no block-data support and all timing/error handling is hardcoded around simple polling.
