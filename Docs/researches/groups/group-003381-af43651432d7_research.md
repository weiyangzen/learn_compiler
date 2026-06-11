## `sources/bpf-next/drivers/tty/serial/bcm63xx_uart.c`
- Broadcom BCM63xx platform UART driver wired into `uart_ops`, `uart_driver`, platform probe/remove, optional console, and OF earlycon for `"brcm,bcm6345-uart"`.
- Key symbols: `ports[BCM63XX_NR_UARTS]`, register helpers `bcm_uart_readl/writel`, IRQ masks (`UART_RX_INT_MASK`, `UART_TX_INT_MASK`, `UART_EXTINP_INT_MASK`), RX/TX engines (`bcm_uart_do_rx`, `bcm_uart_do_tx`), and termios programming in `bcm_uart_set_termios`.
- Dependencies/integration: Linux serial core, TTY flip buffer APIs, DT alias lookup (`serial`/`uart`), clock lookup (`refclk` or DT clock 0), and console/earlycon helpers.
- Risks/study notes: hard-coded `BCM63XX_NR_UARTS=2` and FIFO size 16; flow control is explicitly noted as untested; `PARODD` handling sets `*_PAREVEN` bits, so odd/even semantics are hardware-specific and worth cross-checking; probe uses `clk_get_rate(clk) / 2`, which is an important hardware assumption.

## `sources/bpf-next/drivers/tty/serial/clps711x.c`
- CLPS711x serial driver exposing two `ttyCL*` ports, split TX/RX IRQ handling, modem-control GPIO support, optional console, and a syscon-backed enable/status path.
- Key symbols: `struct clps711x_port`, `UBRLCR_*` format/baud bits, TX/RX IRQ handlers `uart_clps711x_int_tx/rx`, termios builder `uart_clps711x_set_termios`, and IrDA line-discipline hook `uart_clps711x_set_ldisc`.
- Dependencies/integration: serial core, `regmap` access to CLPS711x syscon (`SYSFLG_OFFSET`, `SYSCON_OFFSET`), DT `syscon` phandle, clock framework, and `serial_mctrl_gpio` for CTS/DSR/CAR/DTR/RTS plumbing.
- Risks/study notes: TX enable is modeled by enabling/disabling the TX IRQ line rather than a hardware TX interrupt bit; `s->tx_enabled` is seeded to `1` before IRQ requests, so startup behavior depends on the initial IRQ state; port enable/disable lives in syscon, not in the UART MMIO block.

## `sources/bpf-next/drivers/tty/serial/cpm_uart.c`
- Core serial driver for Freescale CPM SMC/SCC UARTs, covering buffer-descriptor DMA-style IO, OF probing, console, poll mode, GPIO modem lines, and CPM1/CPM2 differences.
- Key symbols: `struct uart_cpm_port` usage throughout, BD-driven RX/TX paths (`cpm_uart_int_rx`, `cpm_uart_tx_pump`, `cpm_uart_initbd`), hardware init split by block type (`cpm_uart_init_scc`, `cpm_uart_init_smc`), and console/poll helpers built on `cpm_uart_early_write`.
- Dependencies/integration: CPM DPRAM/MURAM allocation, CPM command interface (`cpm_command`, `cpm_setbrg`), device-tree properties (`fsl,cpm-brg`, `fsl,cpm-command`), Linux serial core, OF IRQ/address helpers, DMA-coherent host buffers, and optional GPIO descriptors for modem signals.
- Risks/study notes: heavy reliance on architecture-specific CPM headers and big-endian MMIO semantics; console and non-console paths allocate buffers differently; `probe_index++` determines line numbering rather than DT aliases; multiple paths busy-wait or sleep around TX drain and BD state, so shutdown/console timing is a key area to trace.

## `sources/bpf-next/drivers/tty/serial/cpm_uart.h`
- Shared CPM UART definitions: major/minor, FIFO counts/sizes, GPIO slot numbering, `UART_NR`, and the `struct uart_cpm_port` state carried by the core driver.
- Important symbols: `IS_SMC`, `FLAG_SMC`, `FLAG_CONSOLE`, `RX_NUM_FIFO/TX_NUM_FIFO`, BD/DPRAM-related fields, and GPIO indices `GPIO_CTS`..`GPIO_RI`.
- Dependencies/integration: pulls in `asm/cpm1.h` or `asm/cpm2.h` depending on config, and defines `DPRAM_BASE` from `cpm_muram_addr(0)`.
- Risks/study notes: `cpu2cpm_addr`/`cpm2cpu_addr` cast addresses and DMA handles to `u32`, so the implementation is tightly bound to 32-bit CPM address assumptions; both helpers `BUG()` on range mismatch, making buffer bookkeeping correctness critical.

## `sources/bpf-next/drivers/tty/serial/digicolor-usart.c`
- Conexant Digicolor USART driver with platform/DT binding, standard `uart_ops`, optional console, and a delayed-work RX polling workaround for limited FIFO interrupt behavior.
- Key symbols: `struct digicolor_port`, register map `UA_*`, work item `digicolor_rx_poll`, combined IRQ handler `digicolor_uart_int`, and startup/termios logic that enables FIFO mode and programs simple integer divisors.
- Dependencies/integration: serial core, platform IRQ/resource helpers, clock framework, delayed workqueues, and DT alias `"serial"` with compatible `"cnxt,cx92755-usart"`.
- Risks/study notes: RX completeness depends on a 100 ms polling loop because hardware cannot interrupt below half-FIFO threshold; `get_mctrl` always reports only `TIOCM_CTS`; `break_ctl` and `set_mctrl` are stubs, so modem/break support is effectively absent.

## `sources/bpf-next/drivers/tty/serial/dz.c`
- DECstation DZ quad-port serial driver using one shared mux/IRQ, per-line `uart_port`s, DEC-specific MMIO layout, and optional console support.
- Key symbols: `struct dz_mux`/`struct dz_port`, shared interrupt fanout (`dz_interrupt`, `dz_receive_chars`, `dz_transmit_chars`), register accessors `dz_in/dz_out`, and port lifecycle via `dz_request_port`, `dz_startup`, `dz_set_termios`, `dz_reset`.
- Dependencies/integration: DECstation platform globals (`dec_kn_slot_base`, `dec_interrupt`, `mips_machtype`, `IOASIC`), serial core, and shared MMIO/IRQ guards implemented with atomics across the four logical lines.
- Risks/study notes: modem control is partial and mostly meaningful only on the modem line; break handling is partly emulated; supported baud table tops out at 9600; shared register offsets (`DZ_RBUF`/`DZ_LPR`, `DZ_MSR`/`DZ_TDR`) make sequencing and mode state easy to misuse.

## `sources/bpf-next/drivers/tty/serial/dz.h`
- Header for the DZ driver defining register bits, per-line constants, baud encodings, register offsets, and queue sizing constants.
- Important symbols: CSR flags (`DZ_TRDY`, `DZ_RIE`, `DZ_MSE`, `DZ_CLR`), RX error bits (`DZ_OERR`, `DZ_FERR`, `DZ_PERR`, synthetic `DZ_BREAK`), line extractors `LINE`/`UCHAR`, and LPR baud/format encodings.
- Dependencies/integration: consumed directly by `dz.c`; encodes the hardware register ABI the driver writes and interprets.
- Risks/study notes: register offsets intentionally overlap by access mode (`DZ_RBUF` vs `DZ_LPR`, `DZ_MSR` vs `DZ_TDR`); `DZ_BREAK` is a software-only flag layered onto framing-error handling, not a native hardware bit.

## `sources/bpf-next/drivers/tty/serial/earlycon-riscv-sbi.c`
- Minimal earlycon backend for RISC-V SBI consoles, selecting either legacy SBI v0.1 putchar or debug console extension writes.
- Key symbols: `sbi_putc`, `sbi_0_1_console_write`, `sbi_dbcn_console_write`, and `early_sbi_setup` registered with `EARLYCON_DECLARE(sbi, ...)`.
- Dependencies/integration: `asm/sbi.h`, `uart_console_write`, and runtime selection via `sbi_debug_console_available` plus `CONFIG_RISCV_SBI_V01`.
- Risks/study notes: output-only implementation; `sbi_dbcn_console_write` stops on negative return and does not retry alternate backends; setup fails with `-ENODEV` if neither SBI path is available.

## `sources/bpf-next/drivers/tty/serial/earlycon-semihost.c`
- Very small semihosting earlycon backend that routes early boot console text through `smh_putc`.
- Key symbols: `smh_write`, `early_smh_setup`, and `EARLYCON_DECLARE(smh, ...)`.
- Dependencies/integration: `asm/semihost.h` and generic `uart_console_write`; no MMIO or baud parsing logic is needed here.
- Risks/study notes: output-only and entirely dependent on semihost availability in the execution environment; setup unconditionally installs the write hook.

## `sources/bpf-next/drivers/tty/serial/earlycon.c`
- Generic early console registration framework: parses kernel params/DT data, maps early UART MMIO, matches registered earlycon backends, and registers the boot console.
- Key symbols: singleton `early_con`/`early_console_dev`, `parse_options`, `register_earlycon`, `setup_earlycon`, `param_setup_earlycon`, and `of_setup_earlycon`.
- Dependencies/integration: console core, `uart_parse_earlycon`, optional fixed earlycon fixmap, DT flat-tree helpers, ACPI SPCR enable path, and linker-provided `__earlycon_table`.
- Risks/study notes: name parsing strips trailing digits into `console->index`; option parsing mutates `device->port` before backend setup; matching prefers entries with empty `compatible` first, then retries all entries; only some option forms pass the raw options string to backend `setup()`.

## `sources/bpf-next/drivers/tty/serial/fsl_linflexuart.c`
- Freescale/NXP LINFlexD UART driver with platform probe, standard serial-core integration, optional console, and an earlycon-to-console handoff workaround.
- Key symbols: register families `LINCR1/LINIER/LINSR/UARTCR/UARTSR`, TX/RX paths (`linflex_put_char`, `linflex_transmit_buffer`, `linflex_rxint`), init-mode reconfiguration (`linflex_setup_watermark`, `linflex_set_termios`), and earlycon buffering state guarded by `init_lock`.
- Dependencies/integration: DT compatible `"fsl,s32v234-linflexuart"`, serial core, platform IRQ/resource helpers, and PM suspend/resume via `uart_suspend_port`/`uart_resume_port`.
- Risks/study notes: startup requests IRQ with `devm_request_irq` and shutdown frees it with `devm_free_irq`; baud programming is implicit in `uart_set_options`/termios flow rather than a dedicated helper; console handoff buffering is specialized and only active when earlycon and runtime console share the same MMIO instance.

## `sources/bpf-next/drivers/tty/serial/fsl_lpuart.c`
- Large multi-SoC Freescale/NXP LPUART driver supporting 8-bit and 32-bit register layouts, DMA RX/TX, RS-485, runtime/system PM, console, poll mode, and multiple earlycon variants.
- Key symbols: `struct lpuart_port`, SoC descriptors `lpuart_soc_data`, split ops tables `lpuart_pops`/`lpuart32_pops`, DMA pipeline (`lpuart_dma_tx`, `lpuart_start_rx_dma`, cyclic RX ring handling), watermark/FIFO setup, and 32-bit baud solver `__lpuart32_serial_setbrg`.
- Dependencies/integration: clocks (`ipg`, optional `baud`), DMA engine and scatterlists, runtime PM/autosuspend, pinctrl sleep/default states, DT compatible table for VF/LS/i.MX families, RS-485 serial core hooks, and multiple earlycon registrations keyed by compatible string.
- Risks/study notes: this file contains the most stateful behavior in the group; there are distinct 8-bit and 32-bit hardware paths with different error-clearing rules, DMA idle handling, and break generation; suspend/resume interacts with DMA teardown and wakeup enablement; several SoC-specific assumptions exist around FIFO depth, register offset (`IMX_REG_OFF`), global reset, and baud clock source.
