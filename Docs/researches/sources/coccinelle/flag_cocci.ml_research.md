# Research: sources/coccinelle/flag_cocci.ml

## Purpose
This module collects top-level Coccinelle runtime flags related to output mode, display choices, rewriting style, and a few global execution toggles.

## Important APIs/Data Structures
- Output/display refs: `show_c`, `show_cocci`, `show_diff`, `force_diff`, `show_flow`, `show_ctl_tex`, `show_ctl_text`, `show_binding_in_out`, `show_dependencies`.
- Rewrite/output mode refs: `inplace_modif`, `selected_only`.
- Misc refs: `verbose_cocci`, `windows`, `popl`, `timeout`, `use_saved_typedefs`.
- CTL formatting refs: `inline_let_ctl`, `show_mcodekind_in_ctl`.

## Control Flow
There is no procedural logic; these refs are initialized and then mutated by the CLI layer or read by runtime subsystems to change output and execution behavior.

## Dependencies
The file is self-contained and only depends on OCaml references.

## Integration Points
`enter.ml` maps many command-line switches directly onto these refs. Printers, diff generation, control-flow display, and timeout handling all read these globals.

## Risks
Like other flag modules, process-global mutable state can leak across runs if not reset by embedding code. Some flags are historical or niche (`windows`, `popl`), which increases the chance of stale semantics if rarely exercised.

## Test/Build Signals
Runtime behavior under CLI flags is the practical validation path. Build checks here are minimal because the file is mostly declarations.
