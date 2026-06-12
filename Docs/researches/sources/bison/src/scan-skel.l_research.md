# Research: sources/bison/src/scan-skel.l

Purpose
- Implements the Flex scanner that processes Bison skeleton templates, handling escaped `@` sequences, M4-adjacent text, and a small directive language used to control output file mapping and diagnostics.

Important APIs/Data Structures
- Exposes `scan_skel` and `skel_scanner_free`.
- Defines `at_directive` callbacks for `@basename`, `@complain`, and `@output`.
- Uses scanner states `SC_AT_DIRECTIVE_ARGS` and `SC_AT_DIRECTIVE_SKIP_WS` to parse directive arguments.

Control Flow
- In the initial state, plain text is echoed to `yyout`, escape sequences like `@@`, `@{`, and `@}` are decoded, and known directives transition into argument-collection mode.
- Directive parsing accumulates arguments on an obstack until `@,` or `@)` terminates them, then dispatches to the selected callback.
- `at_output` switches the physical output file, `at_complain` reconstructs a `location` and forwards a complaint, and `at_basename` writes the basename of a path.
- `scan_skel` initializes scanner storage once, wires debug flags from `trace_skeleton`, and runs the lexer over the provided input stream.

Dependencies
- Includes `complain.h`, `files.h`, `getargs.h`, and `scan-skel.h`, plus path helpers like `dirname.h` and `path-join.h`.
- Uses shared obstack helpers and scanner macros from `system.h` and `flex-scanner.h`.

Integration Points
- Sits directly in the parser skeleton generation pipeline, turning template-level directives into concrete output-file operations and mapped diagnostics.
- Uses `map_file_name` and `output_file_name_check` from the file subsystem to keep generated file references consistent.

Risks
- Directive parsing is deliberately strict and fatal on malformed `@` usage, so template typos stop generation immediately.
- Output switching during scanning means partial output files are possible if failures occur after `@output`.
- Like the other scanners, it uses global Flex state and is not reentrant.

Test/Build Signals
- Build requires Flex generation and the expected template helper functions.
- Good tests should cover escaping, directive arity errors, output switching, mapped diagnostics, and detection of suspicious `b4_` or `m4_`-looking sequences in emitted output.
