# Research: sources/bpf-next/drivers/usb/typec/tipd/trace.h

Source group: `group-003465-ffb0b8871b85`
Grouped report: `Docs/researches/groups/group-003465-ffb0b8871b85_research.md`

## `sources/bpf-next/drivers/usb/typec/tipd/trace.h`
- **Purpose:** Defines tracepoints and symbolic pretty-printers for TPS6598x/CD321x/TPS25750 IRQ, status, power-status, and data-status events.
- **Important symbols:** `show_irq_flags`, `show_cd321x_irq_flags`, `show_status_*`, `show_power_status_*`, `show_data_status_*`, and `TRACE_EVENT(...)` blocks such as `tps6598x_irq`, `cd321x_data_status`, and `tps25750_power_status`.
- **Dependencies:** `tps6598x.h` for bit definitions, kernel tracepoint macros, and Type-C/PD constants used in symbolic printing.
- **Integration role:** Gives low-level observability for register changes and interrupt reasons without changing functional logic.
- **Risks:** The formatting macros hard-code interpretation masks per chip family; if register layouts drift, traces can become misleading without compile-time failure. This is diagnostic-only, but debug quality depends on header accuracy.
- **Study notes:** This file is useful when reverse-mapping driver behavior to register-level state. The status masks (`TPS6598X_STATUS_FLAGS_MASK`, `TPS25750_STATUS_FLAGS_MASK`) show which bits are treated as enums versus boolean flags.
