# Research: sources/binutils-gdb/gold/script.h

Source group: `group-000443-74e6d3bdea1b`
Grouped report: `Docs/researches/groups/group-000443-74e6d3bdea1b_research.md`

## `sources/binutils-gdb/gold/script.h`
- Purpose: public declarations for the script subsystem: expression evaluation, version-script state, symbol assignments/assertions, script-wide options/state, and script-reading entry points.
- Important symbols:
  `Expression` is the abstract base for linker-script expressions, with `eval`, `eval_with_dot`, and `eval_maybe_dot` exposing the core “absolute vs section-relative vs dot-aware” evaluation API used throughout layout.
  `Version_script_info` is the retained versioning model with finalize/build/lookup/query APIs and internal exact/glob match structures.
  `Symbol_assignment` and `Script_assertion` are reusable units used both inside and outside `SECTIONS`.
  `Script_options` is the top-level script state owned by command-line/layout code: it collects non-`SECTIONS` symbol assignments/assertions, the `Version_script_info`, and the `Script_sections`.
  entry points `read_input_script`, `read_commandline_script`, `read_version_script`, and `read_dynamic_list` define the external ways script parsing enters gold.
- Dependencies/configuration: includes `elfcpp.h` and `script-sections.h`; forward-declares most linker-core types. `Script_options` exposes the main surface area consumed by `Command_line` and `Layout`.
- Integration role: this header ties together the two major halves shown in this work item: `script.cc` parses and populates `Script_options`, while `script-sections.cc` executes the `Script_sections` member during layout.
- Risks: many semantics depend on later phases rather than immediate parse-time validation, especially expression and symbol assignment evaluation. The API also exposes several mutable global-ish script states through one object, so ordering between parse, symbol finalization, and layout is critical.
- Study notes: for architecture, think of `Script_options` as the script session object, `Script_sections` as the section-layout executor, and `Expression` as the common currency passed through both parsing and layout phases.
