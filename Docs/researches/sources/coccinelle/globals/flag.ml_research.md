# Research: sources/coccinelle/globals/flag.ml

## Purpose
This module collects global execution flags and shared mutable runtime context that do not belong specifically to matcher output or frontend display.

## Important APIs/Data Structures
- Scanner selection via `type scanner` and `scanner : scanner ref`.
- Toolchain/runtime paths: `ocamlc`, `ocamlopt`, `ocamldep`, `ocamlfind`, `ocaml_lib_search_path`, `pyoutput`.
- Current execution context: `patch`, `currentfile`, `currentfiles`, `current_element`, `current_element_pos`, `dir`.
- Virtual rule state: `defined_virtual_rules`, `defined_virtual_env`, `set_defined_virtual_rules`, `reset_virt`.
- Language-mode state: `c_plus_plus`, `set_c_plus_plus`, `ibm`.
- Parallelism and include flags: `include_headers`, `no_include_cache`, `parmap_cores`, `parmap_chunk_size`.
- `cocci_attribute_names` registry.

## Control Flow
Most of the file is ref initialization. The main logic lies in `set_defined_virtual_rules`, which splits `name=value` definitions between virtual-rule presence and virtual environment bindings, `reset_virt`, `set_c_plus_plus`, and `add_cocci_attribute_names`.

## Dependencies
It depends on `Commands` for tool paths and on `Str` for splitting virtual rule definitions.

## Integration Points
`enter.ml` writes many of these refs directly from command-line options and reads others during execution. `coccilib.ml` exposes some of this state back to OCaml scripts via `dir ()` and `files ()`.

## Risks
This is one of the central state bags for the entire application, so stale values can easily leak across embedded runs. `set_defined_virtual_rules` overloads a single string syntax for two meanings, which is compact but easy to misuse.

## Test/Build Signals
Option parsing in `enter.ml` exercises much of this surface. The `--version`, `--c++`, `-D`, and parallelism-related options are direct runtime probes for this state.
