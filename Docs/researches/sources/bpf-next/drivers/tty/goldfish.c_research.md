# Research: sources/bpf-next/drivers/tty/goldfish.c

Source group: `group-003372-22407aa47cf3`
Grouped report: `Docs/researches/groups/group-003372-22407aa47cf3_research.md`

## `sources/bpf-next/drivers/tty/goldfish.c`
Purpose: tty and console driver for the Goldfish/Ranchu emulator serial device.

Important symbols/configuration: register layout is defined by `GOLDFISH_TTY_REG_*`; `goldfish_tty_rw()` abstracts I/O, using direct virtual addresses for legacy Goldfish and DMA-mapped physical addresses when `GOLDFISH_TTY_REG_VERSION > 0` (Ranchu); per-line state lives in `struct goldfish_tty`; `goldfish_tty_interrupt()` pulls available bytes into the tty flip buffer; each probed device also registers a console instance named `ttyGF`.

Dependencies: platform devices, MMIO, DMA API, tty core, console framework, OF matching on `"google,goldfish-tty"`, and earlycon support when `CONFIG_GOLDFISH_TTY_EARLY_CONSOLE` is enabled.

Integration role: dynamically creates a shared tty driver on first probe, then registers one tty/console per platform device line. It is emulator-oriented infrastructure for guest serial I/O.

Risks: driver-wide arrays and line-count accounting are global and mutex-protected; `write_room()` returns a constant large value rather than hardware-backed space; `chars_in_buffer()` reads device `BYTES_READY`, which appears to reflect inbound availability rather than queued outbound bytes; console and tty registration happen per-device, so partial probe/remove ordering matters.

Study notes: the most important branch is versioned I/O behavior in `goldfish_tty_rw()`. Also note how the first probed device triggers driver allocation and later ones reuse global state.
