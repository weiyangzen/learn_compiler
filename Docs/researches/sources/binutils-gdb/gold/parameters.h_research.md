# Research: sources/binutils-gdb/gold/parameters.h

Source group: `group-000440-15220b84a3bb`
Grouped report: `Docs/researches/groups/group-000440-15220b84a3bb_research.md`

## `sources/binutils-gdb/gold/parameters.h`

- **Purpose:** Declares the `Parameters` API and the global `parameters` pointer used across the linker.
- **Important symbols/configuration:**
  - `Parameters` stores `Errors*`, `Timer*`, `const General_options*`, `Target*`, static-link state, cached debug flags, incremental mode, and the once-runner pointer.
  - Inline helpers gate access: `options_valid()`, `target_valid()`, `sized_target<size,big_endian>()`, `doing_static_link()`, `debug()`.
  - `Target_size_endianness` packs architecture width/endian into a small enum for dispatch.
  - Free functions (`set_parameters_*`, `parameters_force_valid_target`, `parameters_clear_target`) expose the singleton mutation API without exporting the mutable instance itself.
  - `is_debugging_enabled(type)` is a very common convenience wrapper over cached debug bits.
- **Dependencies:** Only forward declarations here; full types come from consumers. It relies on `gold_assert` and debug flag definitions being available where included.
- **Integration role:** This is the stable interface layer for global linker state. Many subsystems can include it without taking the heavier `options.h`/`target.h` dependency transitively.
- **Risks:** The API encodes ordering assumptions through assertions rather than types: callers must not read options/target/static-link status before initialization. The templated `sized_target()` is unchecked beyond the caller-supplied template arguments, so mismatch is UB-style bad cast territory if assertions are disabled.
- **Study notes:** Pair this with `parameters.cc`: the header shows intended usage boundaries, while the `.cc` shows how defaults and validations are applied.
