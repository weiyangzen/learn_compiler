# Research: sources/gcc/gcc/genmddeps.cc

## Purpose
`genmddeps.cc` is a narrow build-helper generator that scans a machine description input set and emits a makefile dependency fragment for all included `.md` files. Its output is not target logic; it is build metadata used to keep generated artifacts up to date when md includes change.

## Important APIs/data structures
The core data structure is `struct filedep`, a simple singly linked list storing each included pathname in encounter order. Global pointers `deps` and `last` maintain append-only insertion without a separate tail search.

The main integration hook is `include_callback = add_filedep;`. `read-md.h` exposes this callback so the md reader reports each included file back to the generator. `noop_reader reader;` supplies the parser front-end, and `reader.read_md_files(argc, argv, NULL)` drives the scan.

Memory allocation goes through GCC support macros such as `XNEW`, matching the rest of the generator infrastructure.

## Control flow
`main` sets `progname`, registers `add_filedep` as the include callback, and invokes the md reader over the command-line inputs. If parsing fails, it exits with `FATAL_EXIT_CODE`.

After the read completes, the code terminates the linked list with `*last = NULL`, prints `MD_INCLUDES =` followed by a backslash-continued list of all captured include pathnames, then emits one empty make rule per dependency. Those empty rules are intentional: they prevent `make` from failing when a previously included file has been removed.

The final return path flushes `stdout` and treats stream errors as fatal.

## Dependencies
Direct includes are limited to GCC support headers and `read-md.h`. Functionally, the file depends on:

- The md parsing framework to traverse source md files and invoke `include_callback`.
- GCC error/status conventions from `errors.h` and exit codes from the common support headers.
- GCC allocation helpers from `system.h` / `coretypes.h`.

There is no dependency on rtl generation, optabs, or target-specific lowering logic.

## Integration points
The file integrates into the build as a preprocessing step for md-driven generators. Other build rules can consume the emitted `MD_INCLUDES` variable and the empty targets to model dependency edges between generated outputs and included md fragments.

Its only semantic handshake with the md reader is the global `include_callback`. That makes the generator deliberately passive: it does not inspect md contents itself beyond the include graph exposed by `read-md.h`.

## Risks
The linked list records pathnames exactly as supplied by the reader, with no deduplication. Repeated includes could therefore duplicate entries in the variable and emitted targets. That is probably tolerated by `make`, but it can bloat output.

The generator assumes include reporting order is stable enough for reproducible output. If the reader changes traversal order, dependency fragments would reorder even when the include set is unchanged.

Because it emits raw pathnames, any unusual escaping needs must be handled upstream by the md reader or build conventions.

## Test/build signals
Successful execution requires `reader.read_md_files` to parse the provided md inputs without fatal diagnostics. The observable build signal is a dependency fragment on `stdout` containing:

- One `MD_INCLUDES =` variable assignment with continuation lines.
- One empty target block per included file.

Failure signals are a nonzero exit code from md parsing or an `stdout` write error on flush.
