# Research: sources/gcc/gcc/m2/gm2-gcc/m2pp.def

## Purpose
`m2pp.def` is the Modula-2 definition module that exposes a narrow C binding for the pretty-printer dump subsystem implemented in `m2pp.cc`.

## Important APIs/data structures
- Imports `ADDRESS` from `SYSTEM` and `tree` from `gcctypes`.
- Exposes:
  - `CreateDumpGimple (templatename: ADDRESS; templatelen: CARDINAL)`
  - `CloseDumpGimple`
  - `DumpGimpleFd (fd: INTEGER; fndecl: tree)`
- Notably, it does not expose `m2pp_dump_gimple`; the internal dump-by-kind entry point stays on the C/C++ side.

## Control flow
- This file has no executable logic. Its control role is to define the foreign-function boundary used by Modula-2 code that wants to create dump files, close them, or write tree dumps to an fd.

## Dependencies
- Depends on the foreign binding conventions of `DEFINITION MODULE FOR "C"`.
- Depends semantically on `m2pp.cc` implementing the declared procedures with compatible calling conventions and parameter layout.

## Integration points
- Serves as the Modula-2-side contract for the dump facility.
- Any Modula-2 module importing `m2pp` will compile against this procedure surface rather than the broader debugger-oriented helpers in `m2pp.h`.

## Risks
- The interface surface is intentionally incomplete relative to `m2pp.h`; callers needing `m2pp_dump_gimple` cannot get it through this definition module.
- `templatename` is modeled as raw `ADDRESS`, so type safety is minimal and callers must supply a valid C string buffer and matching length convention.
- If `m2pp.cc` changes signatures or semantics without updating this file, the Modula-2 FFI boundary will silently drift.

## Test/build signals
- Primary build signal is successful generation/compilation of Modula-2 code that imports `m2pp`.
- Runtime signal is successful creation and closure of dump files through the exposed procedures.
