# Research: sources/bpf-next/drivers/media/tuners/tuner-i2c.h

Source group: `group-002242-3a369d061dd8`
Grouped report: `Docs/researches/groups/group-002242-3a369d061dd8_research.md`

## `sources/bpf-next/drivers/media/tuners/tuner-i2c.h`
- Purpose: shared I2C helpers, logging macros, and hybrid-tuner instance management for multiple tuner drivers in this directory.
- Important symbols: `struct tuner_i2c_props`; inline transfer helpers `tuner_i2c_xfer_send/recv/send_recv`; logging macros `tuner_warn/info/err/dbg`; `hybrid_tuner_request_state`, `hybrid_tuner_release_state`, `hybrid_tuner_report_instance_count`.
- Dependencies: Linux I2C core, slab allocation, caller-provided global `LIST_HEAD` for shared-instance drivers.
- Integration role: TEA/XC/simple tuner drivers rely on this header for transport and for deduplicating state when analog/digital sides share the same tuner hardware.
- Risks: logging macros assume a local `priv` symbol; hybrid macros are intrusive and require specific struct members and locking discipline by callers.
- Study notes: this header explains why many attach paths can return an existing shared private object instead of allocating a new one.
