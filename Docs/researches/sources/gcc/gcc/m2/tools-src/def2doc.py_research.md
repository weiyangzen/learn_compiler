# Research: sources/gcc/gcc/m2/tools-src/def2doc.py

## Purpose
Generates library documentation from Modula-2 definition modules, emitting either Texinfo or Sphinx/ReStructuredText with menus, nodes, index entries, and code/example blocks.

## Important APIs/data structures
- `state` class tracks declaration context (`VAR`, `TYPE`, `CONST`) and output block mode (`code`, `index`).
- Emission helpers: `emit_node`, `emit_section`, `emit_sub_section`, `emit_index`, `emit_example_*`, `emit_page`.
- Parsing helpers: `remote_initial_comments`, `removeable_field`, `remove_fields`, `check_index`, `demangle_system_datatype`, `parse_definition`, `parse_modules`.
- Directory/build lookup helpers: `module_menu`, `check_directory`, `found_file`, `find_file`, `display_modules`.

## Control flow
- `main` parses arguments, opens the chosen output stream, and calls `handle_file`.
- In whole-library mode, it emits top-level copyright/menu content and iterates known library classes.
- For each module, `parse_definition` skips initial comments, seeks the `DEFINITION` line, then streams module content through either Texinfo or Sphinx emitters.
- `check_index` infers index entries from procedures, variables, types, and constants while the module text is copied.

## Dependencies
- Uses Python stdlib `argparse`, `os`, and `sys`.
- Depends on build/source directory layout and on `.def`, `README.texi`, or `README.rst` files being present in expected locations.

## Integration points
- Converts checked-in interface definitions into published library documentation.
- The fallback documentation note in `target-independent/readme.txt` relates to this generation pipeline.

## Risks
- Parsing is heuristic and text-based rather than grammar-based, so unusual formatting may produce bad indexes or malformed output.
- `module_menu` and `display_modules` each check `source` twice where one branch appears intended for `build`, suggesting a duplicated-condition bug.
- Documentation shape depends on convention-heavy source comments like removable metadata fields and special placeholders such as `@SYSTEM_DATATYPES@`.

## Test/build signals
- Primary signal is successful generation of Texinfo or Sphinx output from representative library directories.
- Output diffs and index completeness are the practical verification method; there are no embedded tests.
