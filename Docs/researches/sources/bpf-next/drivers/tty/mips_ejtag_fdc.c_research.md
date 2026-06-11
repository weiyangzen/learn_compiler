# Research: sources/bpf-next/drivers/tty/mips_ejtag_fdc.c

Source group: `group-003374-441932b2f89c`
Grouped report: `Docs/researches/groups/group-003374-441932b2f89c_research.md`

## `sources/bpf-next/drivers/tty/mips_ejtag_fdc.c`
- Purpose: built-in TTY/console/KGDB driver for MIPS EJTAG Fast Debug Channels. It exposes 16 per-CPU tty channels, supports a console and early console, and optionally uses the same transport for KGDB.
- Important symbols/configuration: register offsets/bitfields for FDC CSRs; `NUM_TTY_CHANNELS`; polling fallback interval `FDC_TTY_POLL`; `struct mips_ejtag_fdc_tty` for device-global state and `struct mips_ejtag_fdc_tty_port` for per-channel buffers/locks. The custom `fdc_word` encoding compacts 1-4 bytes into a single FDC word via `mips_ejtag_fdc_encode()` / `decode()`.
- Dependencies: MIPS CDMM discovery (`mips_cdmm_early_probe`, `builtin_mips_cdmm_driver`), tty core, console core, kthreads, timers, raw/spin locks, optional `CONFIG_MAGIC_SYSRQ`, `CONFIG_MIPS_EJTAG_FDC_EARLYCON`, and `CONFIG_MIPS_EJTAG_FDC_KGDB`.
- Integration role: probe allocates the tty driver, maps registers, sizes per-port xmit buffers from hardware FIFO depth, starts a CPU-pinned writer kthread, and either installs IRQ-driven RX/TX handling or starts a pinned polling timer. Console write paths bypass tty buffering and write directly to per-CPU FDC registers.
- Risks: strongly CPU-affine design means correctness depends on keeping console, timer, and writer thread on the expected CPU. The encoder loop is subtle and worth auditing carefully. Shutdown ordering is important: RX buffers are nulled under raw lock because timer/IRQ may still race. `wait_for_completion(&xmit_empty)` in port shutdown can block on TX progress.
- Study notes: the file has three layered interfaces over one transport: normal tty, console/earlycon, and KGDB. Read them separately after understanding the FDC word format and the common event handler `mips_ejtag_fdc_handle()`.
