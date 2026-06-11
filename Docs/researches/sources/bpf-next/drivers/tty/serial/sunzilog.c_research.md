# Research: sources/bpf-next/drivers/tty/serial/sunzilog.c

Source group: `group-003389-183dac927102`
Grouped report: `Docs/researches/groups/group-003389-183dac927102_research.md`

## `sources/bpf-next/drivers/tty/serial/sunzilog.c`
Zilog 8530/ESCC serial driver for Sparc, handling both normal serial channels and console keyboard/mouse channels. The central model is `struct uart_sunzilog_port` with cached `curregs[]`, a shared IRQ chain across all discovered channels, and transmit/register-update coordination through `SUNZILOG_FLAG_TX_ACTIVE` and `SUNZILOG_FLAG_REGS_HELD`; key functions are `__load_zsregs`, `sunzilog_receive_chars`, `sunzilog_status_handle`, `sunzilog_transmit_chars`, `sunzilog_convert_to_zs`, and `sunzilog_init_hw`. It depends on `sunzilog.h`, `serial_core`, OF platform probing, `suncore`, and optional `serio`. Main risks are high complexity around shared interrupt servicing, deferred register programming while TX is active, console/kbd/mouse special cases interleaved with normal TTY behavior, and a visible likely bug in `zs_probe()` where `SUNZILOG_FLAG_IS_CONS` is set on `up->flags` even after matching channel B; study init/probe, then IRQ chain dispatch, then termios and console paths.
