# Research: sources/gcc/gcc/m2/gm2-gcc/m2pp.h

## Purpose
`m2pp.h` is the C/C++ header for the Modula-2 tree pretty-printer and dump subsystem. It exposes dump-file APIs and debugger-oriented printing entry points.

## Important APIs/data structures
- Declares `m2pp_dump_kind`:
  - `M2PP_DUMP_STDOUT`
  - `M2PP_DUMP_PRE_GENERICIZE`
  - `M2PP_DUMP_POST_GENERICIZE`
  - `M2PP_DUMP_FD`
  - `M2PP_DUMP_END`
- Exported dump functions:
  - `m2pp_CreateDumpGimple`
  - `m2pp_dump_gimple`
  - `m2pp_CloseDumpGimple`
  - `m2pp_DumpGimpleFd`
- Debugger helpers in `namespace modula2`:
  - `pf`, `pe`, `pt`, `ptl`, `pv`, `ptcl`, `ps`
- Uses the usual `EXTERN` macro pattern to switch between definition and declaration contexts and to preserve C linkage under g++.

## Control flow
- No runtime logic exists in the header.
- It defines the call surface that other gm2-gcc modules use, especially the statement builder’s pre/post genericization dumps.

## Dependencies
- Requires GCC `tree` to be visible before inclusion.
- Depends on C++ namespace support for the debugger helpers.
- Depends on `m2pp.cc` to implement all declared symbols.

## Integration points
- `m2statement.cc` includes this header and calls `m2pp_dump_gimple`.
- Debuggers and maintainers can call the namespace helpers directly from an interactive session.
- Any C or C++ frontend helper that wants gimple dumps uses this header rather than the Modula-2 `.def` module.

## Risks
- Mixed C linkage plus C++ namespace helpers means inclusion order and compilation language matter.
- The header exposes more functionality than the Modula-2 `.def` file, so language bindings are not symmetric.
- The `tree` type dependency is implicit; incorrect include order will break compilation.

## Test/build signals
- Build signal is successful inclusion in both `m2pp.cc` and downstream gm2-gcc translation units.
- Runtime signal is successful dump emission and interactive helper use.
