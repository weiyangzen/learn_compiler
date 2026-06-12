# Research: sources/gcc/gcc/m2/gm2-libs/cgetopt.def

## Purpose

Low-level binding to the C `getopt`, `getopt_long`, and `getopt_long_only` APIs, including mutable global parser state and constructors for long-option arrays.

## Important APIs/Data Structures

- `Options = ADDRESS` is the opaque handle used to build long-option tables.
- `optarg`, `optind`, `opterr`, and `optopt` mirror the mutable C parser globals.
- `getopt`, `getopt_long`, and `getopt_long_only` expose the three parsing entry points from libc.
- `InitOptions` and `KillOptions` manage the storage behind an `Options` handle.
- `SetOption` fills one option descriptor with name, argument policy, flag pointer, and return value.
- `GetLongOptionArray` returns the raw C array pointer used by the long-option parsing functions.

## Control Flow

The parser flow is the C flow: initialize or populate an `Options` block, call one of the `getopt*` procedures repeatedly, read global state from `optarg`, `optind`, `opterr`, and `optopt`, then release the option block when done.

## Dependencies

- `FROM SYSTEM IMPORT ADDRESS ;`

## Integration Points

- The interface composes with imported modules through the declared types or strings they provide, so downstream code is expected to pass values that already conform to those modules' contracts.
- Even without an explicit `EXPORT` section, the declared procedures and types form the module boundary that peer Modula-2 units consume.
- The presence of raw `ADDRESS` parameters indicates direct runtime or FFI integration points rather than purely type-safe Modula-2 composition.

## Risks

- The API exposes C global parser state directly, so repeated parses, nested parsers, or concurrency would be fragile.
- `Options` is only an `ADDRESS`, and `SetOption` takes raw name pointers, so ownership and zero-terminated-string correctness are the caller’s responsibility.
- Behavior depends on the host libc `getopt` variant, which can differ subtly across platforms.

## Test/Build Signals

The strongest signals are the exported global variables and raw `ADDRESS`-based option array management. Tests should validate short options, long options, optional arguments, repeated parsing, and cleanup of constructed option tables.
