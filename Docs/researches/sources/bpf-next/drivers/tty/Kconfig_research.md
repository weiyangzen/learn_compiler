# Research: sources/bpf-next/drivers/tty/Kconfig

Source group: `group-003372-22407aa47cf3`
Grouped report: `Docs/researches/groups/group-003372-22407aa47cf3_research.md`

## `sources/bpf-next/drivers/tty/Kconfig`
Purpose: top-level configuration menu for the TTY subsystem and a wide range of tty/console/line-discipline drivers.

Important symbols/configuration: `CONFIG_TTY` gates the subsystem; `VT`, `VT_CONSOLE`, `UNIX98_PTYS`, `LEGACY_PTYS`, `LEGACY_TIOCSTI`, and `LDISC_AUTOLOAD` control core ABI and security posture; many driver options here map directly to objects built in `drivers/tty/Makefile`, including `MOXA_*`, `N_HDLC`, `PPC_EPAPR_HV_BYTECHAN`, `GOLDFISH_TTY`, `NULL_TTY`, `RPMSG_TTY`, and more. Submenus are pulled in via `source "drivers/tty/serial/Kconfig"` and later `hvc/` and `serdev/`.

Dependencies: uses standard Kconfig dependency/select mechanics (`PCI`, `PPC`, `RPMSG`, `HAS_IOPORT`, `PM_SLEEP`, etc.) to constrain platform drivers and optional console paths.

Integration role: this file determines which core tty objects and platform-specific drivers become part of the kernel build. Security- and ABI-relevant defaults include `TTY=y`, `UNIX98_PTYS=y`, `LEGACY_PTYS=y`, `LEGACY_TIOCSTI=y`, and `LDISC_AUTOLOAD=y`.

Risks: enabling legacy PTYs/TIOCSTI preserves compatibility but keeps old attack surface; some options are platform- or debug-only yet can silently affect console routing; `select` chains may pull in low-level infrastructure unexpectedly.

Study notes: cross-reference with `drivers/tty/Makefile` and per-driver Kconfig files to see how symbols map to objects and console infrastructure.
