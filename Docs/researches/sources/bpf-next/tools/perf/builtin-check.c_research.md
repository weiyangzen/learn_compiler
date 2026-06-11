# Research: sources/bpf-next/tools/perf/builtin-check.c

Source group: `group-004440-6b4e8d55960f`
Grouped report: `Docs/researches/groups/group-004440-6b4e8d55960f_research.md`

## `sources/bpf-next/tools/perf/builtin-check.c`
- Purpose: provides `perf check feature`, reporting whether specific build-time features are compiled into the current perf binary.
- Important symbols/config: `supported_features[]` maps friendly names and build macros to `is_builtin` flags and optional deprecation tips; `feature_status__printf()` renders colored `[ on ]` / `[ OFF ]`; `has_support()` matches either feature name or macro string; `subcommand_feature()` parses comma-separated feature lists and returns success only if all are enabled.
- Dependencies: compile-time feature macros from the build, parse-options subcommand helper, color/debug utilities.
- Integration role: lightweight CLI introspection for scripting or user diagnostics.
- Risks: result is purely build-time, not runtime capability; unknown features return false and print guidance; `check_usage[0]` is dynamically managed by `parse_options_subcommand`, so manual free at the end matters.
- Study notes: feature aliases intentionally include both human names and raw `HAVE_*` macro identifiers.
