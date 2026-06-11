# Research: sources/binutils-gdb/sim/common/sim-config.c

Source group: `group-000600-fbec077559ec`
Grouped report: `Docs/researches/groups/group-000600-fbec077559ec_research.md`

## `sources/binutils-gdb/sim/common/sim-config.c`
- Purpose: runtime configuration resolution/validation for target byte order, stdio mode, environment, alignment, and optional floating-point mode.
- Important symbols: globals `current_target_byte_order`, `current_stdio`, `current_alignment`, `current_floating_point`; APIs `sim_config_default`, `sim_config`, and `sim_config_print`.
- Dependencies/integration: reads build-time macros from `sim-config.h`, program BFD metadata, and fields on `SIM_DESC`; reports problems via simulator I/O.
- Risks: configuration state is mostly process-global, not per-simulator-instance; byte-order conflicts only print warnings while stdio/alignment conflicts fail hard; the floating-point conflict path prints values with `config_alignment_to_a`, which looks like a copy/paste bug.
- Study notes: `sim_config_default` leaves `STATE_ENVIRONMENT` in `ALL_ENVIRONMENT` as an “unset” sentinel, then `sim_config` resolves final values from tree properties, BFD hints, or build defaults.
