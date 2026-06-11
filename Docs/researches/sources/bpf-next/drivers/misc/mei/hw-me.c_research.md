# Research: sources/bpf-next/drivers/misc/mei/hw-me.c

Source group: `group-002307-5e9e799bdfa9`
Grouped report: `Docs/researches/groups/group-002307-5e9e799bdfa9_research.md`

## `sources/bpf-next/drivers/misc/mei/hw-me.c`
Purpose: ME-family hardware transport backend implementing register IO, reset/startup, interrupt handling, power-gating/D0i3 flows, polling fallback, and platform configuration tables.

Important symbols/configuration:
- Low-level MMIO helpers: `mei_me_reg_read/write()`, `mei_hcsr_read/write()`, `mei_me_mecsr_read()`.
- Transport hooks: `mei_me_hbuf_write()`, `mei_me_read_slots()`, `mei_me_count_full_read_slots()`.
- Reset/start path: `mei_me_hw_config()`, `mei_me_hw_reset()`, `mei_me_hw_ready_wait()`, `mei_me_hw_start()`.
- Low-power flows: `mei_me_pg_enter_sync()`, `mei_me_pg_exit_sync()`, D0i3 helpers and legacy PG helpers.
- IRQ handling: `mei_me_irq_quick_handler()`, `mei_me_irq_thread_handler()`, `mei_me_polling_thread()`.
- Platform config matrix: `struct mei_cfg`, `mei_cfg_list[]`, `mei_me_get_cfg()`, `mei_me_dev_init()`.

Dependencies:
- Uses generic core callbacks from `interrupt.c`, `init.c`, and HBM via `mei_hbm_pg()`.
- Consumes hardware constants from `hw-me-regs.h` and shared version/transport definitions from `hw.h`.
- Tracepoints emitted via `mei-trace.h`.

Integration role:
- Supplies the `mei_hw_ops` vtable for mainstream ME/PCH/GSC devices.
- Converts device-specific transport semantics into the generic MEI core interface.

Risks:
- Reset and power-gating flows interleave wait queues, runtime PM, and interrupt-state transitions; race handling is critical.
- `mei_me_irq_thread_handler()` schedules resets aggressively on malformed read/write outcomes.
- D0i3 logic force-restores `H_RDY` on wake, implying firmware/hardware can drop readiness bits unexpectedly.

Study notes:
- The `mei_me_hw_ops` table is the best summary of what the generic core expects from a transport.
- The config section at the bottom is important: generation quirks, DMA sizing, TRC support, and firmware exclusion logic are data-driven.
