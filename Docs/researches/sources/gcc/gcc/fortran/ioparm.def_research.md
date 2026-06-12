# Research: sources/gcc/gcc/fortran/ioparm.def

## Purpose

`ioparm.def` is a macro-definition table that describes the runtime parameter layout for GNU Fortran I/O operations. It enumerates common fields and per-statement fields for `open`, `close`, `filepos`, `inquire`, `wait`, and `dt` (data transfer), along with flag bits indicating whether each field is present. The file is a schema, not executable logic.

## Important APIs and Data Structures

- `IOPARM(category, field, flag, type)`: the central macro contract. Consumers redefine `IOPARM` to generate structs, offsets, accessors, or other metadata from a single source list.
- Common return/error flags:
  - `IOPARM_common_libreturn_mask`
  - `IOPARM_common_libreturn_ok`
  - `IOPARM_common_libreturn_error`
  - `IOPARM_common_libreturn_end`
  - `IOPARM_common_libreturn_eor`
  - `IOPARM_common_err`, `IOPARM_common_end`, `IOPARM_common_eor`
- Per-operation field groups:
  - `common`
  - `open`
  - `close`
  - `filepos`
  - `inquire`
  - `wait`
  - `dt`
- Special `dt` flags:
  - `IOPARM_dt_list_format`
  - `IOPARM_dt_namelist_read_mode`
  - `IOPARM_dt_f2003`
  - `IOPARM_dt_dtio`
  - `IOPARM_dt_dec_ext`

## Control Flow

There is no runtime control flow in the file itself. Its effective control flow is preprocessor-driven:

- A consumer defines `IOPARM` and possibly includes this file.
- Each `IOPARM(...)` entry expands into consumer-specific code.
- The file order determines the generated layout and therefore ABI expectations for frontend/runtime communication.
- The split of `inquire` flags across `flags` and `flags2` shows that flag-space exhaustion is handled by adding a second bitfield rather than renumbering older bits.

## Dependencies

- The header comment explicitly declares a synchronization dependency: it must stay in sync with `libgfortran/io/io.h` and its `st_parameter_*` structures.
- Type names such as `int4`, `pint4`, `char1`, `char2`, `intio`, `pintio`, `parray`, `pad`, and `common` assume a consumer-side macro/type environment.
- Presence bits are encoded directly as integer constants, so downstream consumers depend on these exact values for protocol compatibility.

## Integration Points

- This file is the clearest frontend/runtime ABI contract in the listed set. Front-end parsing and semantic code decide which I/O specifiers exist; this table decides how those choices are represented when crossing into runtime support.
- The field names line up closely with specifiers parsed in `io.cc`, including `file`, `status`, `access`, `form`, `delim`, `pad`, `asynchronous`, `newunit`, `pending`, `id`, `share`, and `cc`.
- The `dt` group integrates formatted, namelist, internal-unit, asynchronous, record-based, and stream-position data-transfer modes under one runtime parameter block.
- The `common` group provides shared error-reporting and source-location plumbing (`filename`, `line`, `iomsg`, `iostat`) for all operations.

## Risks

- ABI fragility is the main risk. Reordering, removing, or renumbering entries can silently desynchronize the frontend and libgfortran runtime.
- The file depends on convention rather than type-checked interfaces. Incorrect consumer macro definitions can generate invalid layouts without any local indication here.
- Flag-space management is manual. The introduction of `flags2` for `inquire` shows that extending the schema requires careful bit allocation to preserve compatibility.
- Because this is a schema file, many failures would appear only at compile time in generated code or at runtime when the frontend and runtime disagree on parameter layout.

## Test and Build Signals

- The top comment is the strongest build signal: keeping it synchronized with runtime `st_parameter_*` definitions is mandatory for correct builds.
- Successful builds implicitly validate that all consumers can expand `IOPARM(...)` with the expected type environment.
- Runtime I/O regression tests are the likely end-to-end signal for flag-bit correctness and field ordering, especially around uncommon specifiers such as `share`, `cc`, `id`, `pending`, and `newunit`.
- There is no standalone code path to test in isolation from the including translation units.
- I did not run a local build or tests for this report.
