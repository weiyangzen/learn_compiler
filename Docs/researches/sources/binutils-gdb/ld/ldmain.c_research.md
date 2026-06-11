# Research: sources/binutils-gdb/ld/ldmain.c

Source group: `group-000496-d8107d8f61b5`
Grouped report: `Docs/researches/groups/group-000496-d8107d8f61b5_research.md`

## `sources/binutils-gdb/ld/ldmain.c`
- Purpose: main driver for GNU `ld`. It initializes BFD/linker state, parses command line and scripts, loads plugins, runs processing/writing phases, emits map/stats/dependencies, and controls cleanup/error policy.
- Important symbols: globals such as `program_name`, `ld_sysroot`, `output_filename`, `default_target`, `verbose`, `version_printed`, `demangling`, `command_line`, `config`, and the central `link_info`. `link_callbacks` wires BFD callbacks to local handlers like `multiple_definition`, `undefined_symbol`, `reloc_overflow`, and CTF hooks.
- Configuration flow: `main()` seeds defaults for `config` and `link_info`, pre-parses sysroot/emulation, runs `parse_args`, loads plugins, parses default or explicit scripts, finalizes script state with `lang_final`, then runs `lang_process` and `ldwrite`.
- Dependencies: heavy integration with BFD, libiberty, CTF, lexer/parser, emulation layer (`ldemul_*`), file/script handling, constructors, plugin subsystem, map/nocrossref/CTF helpers.
- Integration role: owns lifecycle and error semantics. `xatexit` cleanup deletes failed outputs, removes temp object-only files, and invokes plugin cleanup. It also controls phase accounting for `--stats`.
- Notable behaviors: `get_sysroot()` scans argv before full parse; `get_emulation()` heuristically interprets `-m`; version/script verbosity can dump internal or external linker scripts; `--force-exe-suffix` manually copies output to `.exe`; dependency tracking writes makefile-style outputs.
- Risks/study notes: global mutable state is pervasive. Callback behavior can change link success by toggling `config.make_executable`. Plugin claiming in `add_archive_element()` mutates input BFDs mid-flow. The phase-statistics code is careful but fragile if starts/stops are unbalanced.
