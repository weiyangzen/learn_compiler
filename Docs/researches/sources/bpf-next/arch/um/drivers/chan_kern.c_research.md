# Research: sources/bpf-next/arch/um/drivers/chan_kern.c

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/chan_kern.c`
Purpose: kernel-side channel lifecycle and dispatch layer. It parses configured backend strings, opens/closes channels, manages read/write IRQs, handles window-size and config serialization, and bridges input into TTY flip buffers.

Important symbols/configuration: `need_output_blocking()` switches behavior for time-travel modes; `open_one_chan()` duplicates/blocking-configures `fd_out` when needed; `free_irqs()` and `close_one_chan()` defer IRQ teardown safely; `chan_table[]` maps backend names to `chan_ops`; `parse_chan_pair()` supports `in,out` or single shared endpoints; `chan_interrupt()` performs byte-at-a-time read into the TTY layer.

Dependencies/integration: uses `line_setup_irq`, `um_free_irq`, `register_winch`, `os_*` fd helpers, and per-backend ops from user-side channel files. `CONFIG_NOCONFIG_CHAN` provides stub ops for compiled-out backends.

Risks/study notes: `parse_chan_pair()` mutates the input string in place by writing `'\0'`; callers must pass owned/mutable storage. Secondary-channel parse failure after a successful first parse can leak partially constructed state until the next reset. Input processing is bytewise and reschedules delayed work if TTY buffer room is unavailable, so throughput is intentionally simple rather than high-performance.
