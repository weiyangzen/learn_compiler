# Research: sources/bpf-next/arch/um/drivers/tty.c

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/tty.c`
Purpose: `tty:` channel backend that opens a named host tty device path.

Important symbols/configuration: `tty_chan_init()` parses `:PATH`; `tty_open()` chooses `O_RDONLY`/`O_WRONLY`/`O_RDWR` based on input/output flags and optionally switches raw mode; `tty_ops` reuses generic close/read/write/window helpers.

Dependencies/integration: available through `chan_kern.c` backend parsing.

Risks/study notes: unlike `fd`/`port`, close is just `generic_close`, so raw-mode restoration is not done here. That may be intentional or a behavioral inconsistency.
