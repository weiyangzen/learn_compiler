# Research: sources/bpf-next/drivers/tty/Makefile

Source group: `group-003372-22407aa47cf3`
Grouped report: `Docs/researches/groups/group-003372-22407aa47cf3_research.md`

## `sources/bpf-next/drivers/tty/Makefile`
Purpose: build map for the tty subsystem.

Important symbols/configuration: `obj-$(CONFIG_TTY)` builds core tty objects (`tty_io.o`, `n_tty.o`, `tty_ldisc.o`, `tty_port.o`, etc.); `pty.o` is included for both `LEGACY_PTYS` and `UNIX98_PTYS`; subdirectories `vt/`, `serial/`, `hvc/`, and `serdev/` are conditionally included; platform drivers in this work item include `amiserial.o`, `ehv_bytechan.o`, `goldfish.o`, plus others.

Dependencies: directly reflects Kconfig symbol names. `obj-y += ipwireless/` makes that subtree unconditional within the tty directory once reached by the parent build.

Integration role: defines how the tty subtree composes into the kernel image and which files implement the configured features.

Risks: duplicate object inclusion of `pty.o` is intentional via two config symbols, but understanding resulting build conditions requires knowing kbuild de-dup semantics; unconditional subdirectory includes may hide additional scope outside this subset.

Study notes: use this as the index when navigating from Kconfig options to implementation files.
