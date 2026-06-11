# Research: sources/binutils-gdb/gdb/cli/cli-option.c

Source group: `group-000289-985783d0fdab`
Grouped report: `Docs/researches/groups/group-000289-985783d0fdab_research.md`

## `sources/binutils-gdb/gdb/cli/cli-option.c`
- Purpose: implements GDB’s reusable CLI option parser/completer/help generator for commands that accept `-option` style arguments, plus adapters that expose the same options as `set/show` commands.
- Important symbols: `option_value` is a tagged storage union keyed by `option_def.type`; `option_def_and_value` owns parsed values and handles move-only cleanup for heap-allocated string/filename values; `parse_option` is the core parser; `complete_options` and `process_options` are the public driver functions; `build_help` auto-expands `%OPTIONS%`; `add_setshow_cmds_for_options` bridges option metadata into classic command registration.
- Dependencies: heavily depends on `cli-option.h` metadata, `cli-utils.h` token helpers like `check_for_argument`, `skip_spaces`, numeric/enum parsing from `cli-setshow.h`, completion APIs from `command.h`/`completer.h`, and filename/color helpers from other CLI code.
- Integration role: this is the runtime engine behind declarative `option_def` tables. Commands can share one option schema for parsing, tab completion, help text, and `set/show` registration, which keeps CLI behavior consistent.
- Risks: manual union lifetime management is subtle; only string/filename allocate, so move/destructor correctness matters. Boolean parsing deliberately treats missing values and following `-foo` as `on`, which is convenient but can surprise callers. Unknown-option behavior varies by `process_options_mode`, so callers must choose mode carefully.
- Study notes: completion path is interleaved with parsing rather than separate; delimiter handling around `--` is central; `var_color` values are normalized through `approximate(colorsupport())`, so stored style may differ from raw user input.
