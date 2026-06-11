# Research: sources/binutils-gdb/sim/common/sim-watch.c

Source group: `group-000602-397a5e69c891`
Grouped report: `Docs/researches/groups/group-000602-397a5e69c891_research.md`

## `sources/binutils-gdb/sim/common/sim-watch.c`
- Purpose: implements generic simulator watchpoints with CLI option generation, creation/deletion/listing, event scheduling, and breakpoint/interrupt delivery.
- Important symbols: watchpoint option encoding is computed by `option_to_type`, `option_to_interrupt_nr`, and `type_to_option`; `do_watchpoint_create` parses prefixes (`+` periodic, `!` outside/not-within) and numeric args; `schedule_watchpoint` dispatches to `sim_events_watch_pc`, `sim_events_watch_clock`, or `sim_events_schedule`.
- Dependencies: uses simulator option framework (`sim-options.h`), event subsystem (`sim_events_*` via `sim-main.h`), signal/halt machinery (`sim-signal.h`, `sim_engine_halt`), and allocation helpers (`ZALLOC`, `asprintf`).
- Integration role: `sim_watchpoint_install` registers base commands plus dynamically synthesized `watch-<type>-<action>` options based on `interrupt_names`; targets can supply custom interrupt names/handlers or use the default GDB trap behavior.
- Risks: dynamically allocated option names/docs added in `sim_watchpoint_install` are not freed in visible code; parsing uses `strtoul` with minimal validation; `do_watchpoint_delete` matches by `ident` or `type`, so callers using type deletion intentionally remove all watchpoints of that type.
- Study notes: a special interrupt number equal to `nr_interrupts` means “breakpoint” rather than target interrupt; `sim_watchpoint_init` reschedules previously configured watchpoints after event subsystem reset.
