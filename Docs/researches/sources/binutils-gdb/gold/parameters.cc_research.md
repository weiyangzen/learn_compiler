# Research: sources/binutils-gdb/gold/parameters.cc

Source group: `group-000440-15220b84a3bb`
Grouped report: `Docs/researches/groups/group-000440-15220b84a3bb_research.md`

## `sources/binutils-gdb/gold/parameters.cc`

- **Purpose:** Implements the global linker-wide `Parameters` singleton used to publish errors/timer/options/target/static-link mode and to derive incremental-mode and target defaults.
- **Important symbols/configuration:**
  - `static Parameters static_parameters;` plus exported `const Parameters* parameters`.
  - `Set_parameters_target_once : public Once` ensures `Target` is installed exactly once in normal execution.
  - `Parameters::set_options` copies debug flags from string form, derives `incremental_mode_`, and treats `--verbose` as `DEBUG_FILES`.
  - `check_target_endianness()` validates `-EB/-EL` against selected target.
  - `check_rodata_segment()` rejects `-Trodata-segment` without `--rosegment` unless target isolates executable instructions.
  - `parameters_force_valid_target()` chooses target from `--oformat`, then `-m`, then configured defaults/macros (`GOLD_DEFAULT_*`).
- **Dependencies:** `gold.h` for assertions/diagnostics, `debug.h` for debug flag conversion, `options.h` for option enums, `target.h` and `target-select.h` for target selection and default-target installation.
- **Integration role:** Centralizes early process-wide state. Code throughout gold reads `parameters->options()`, `parameters->target()`, and debug settings without carrying those objects through call chains. Plugin code and output-layout code both rely on target validity and option-derived mode here.
- **Risks:** Global mutable state plus “set once” semantics makes tests/order-of-initialization sensitive; `clear_target()` explicitly exists to recover only in tests. Some accessors assert validity instead of handling unset state. `parameters_force_valid_target()` has fallback logic that depends on configure-time macros, so unsupported size/endianness combinations fail late.
- **Study notes:** The main behavior to retain is that `Parameters` is both a cache and a policy gate: option parsing feeds it first, target discovery may happen later, and incremental mode can be downgraded from AUTO/FULL logic through `set_incremental_full()`.
