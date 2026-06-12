# Research: sources/bison/src/main.c

## Purpose
This is Bison's top-level driver for the frontend executable. It initializes locale and runtime services, parses options, runs the grammar-reading and parser-construction pipeline, emits reports and generated code, applies fix-its when requested, and tears all global subsystems down in a controlled order.

## Important APIs/Data Structures
The only exported symbol is `main`. The file coordinates many global subsystems rather than defining new long-lived data structures. Notable runtime controls are `trace_flag`, `complaint_status`, feature/report flags, and the timing buckets managed through `timevar`.

## Control Flow
Startup handles program naming, gettext domain setup, quoting style, and subsystem initialization (`glyphs`, uniqstrs, muscle table, complaint handling, code scanner). The main pipeline is: parse CLI arguments, read grammar, reduce useless productions, compute derives and nullable sets, generate LR(0) states, refine with `ielr()`, solve conflicts and prune unreachable states, generate parse tables, optionally emit reports/graphs/XML/HTML, free LALR lookahead storage, and optionally emit parser code through `output()`. The `finish:` block centralizes cleanup and final reporting regardless of earlier failures.

## Dependencies
This file includes nearly every high-level subsystem in the frontend: grammar reading, automaton construction, conflicts, counterexamples, tables, output, scanners, skeleton processing, diagnostics, symbols, and timing/statistics libraries.

## Integration Points
`main.c` is the phase-ordering authority for this subset. It defines when `generate_states`, `ielr`, `lalr_update_state_numbers`, `tables_generate`, `output`, and all cleanup functions run. It also bridges CLI options and `%define`-driven behavior into the rest of the codebase through `getargs()` and later conditionals.

## Risks
The main risk is lifecycle ordering across many globals. Some modules, like scanner/parser memory and muscle state, deliberately live longer than their most obvious phase because generated output still needs their data. The `goto finish` error path reduces code duplication but makes it easy for future changes to miss required cleanup or to free a subsystem too early.

## Test/Build Signals
`local.mk` builds this file as the executable entry point. Timing/tracing options, successful output generation, and orderly cleanup without leaks or late crashes are the main runtime signals. Because every phase funnels through this file, almost any integration test exercises it.
