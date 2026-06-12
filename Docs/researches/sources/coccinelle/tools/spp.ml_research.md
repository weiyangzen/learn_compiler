# Research: sources/coccinelle/tools/spp.ml

## Purpose
`spp.ml` is a small wrapper that preprocesses single-file C compilation commands before invoking `spatch`. It also handles non-compilation passthrough by copying inputs to the requested output file.

## Important APIs/Data Structures
- `cpp_flags_filter` keeps only `-D...` and `-I...` flags for the `cpp` invocation.
- `is_compile_command` detects compile mode by searching for `-c`.
- `source_file` extracts `.c` inputs.
- `get_outputfile` removes `-o <file>` from a non-compile command and returns the destination.
- `fix_args` rewrites the source filename to `<file>.i` before invoking `spatch`.
- `WrongArguments` signals malformed `-o` usage.

## Control Flow
`main` inspects `Sys.argv`. If `-c` is present, it requires exactly one `.c` file, runs `cpp` with filtered preprocessor flags to create `<file>.i`, rewrites the original argument list to use that preprocessed file, then executes `spatch`. If `-c` is absent, it treats the command as a copy request, strips out `-o`, and runs `cat <inputs> > <outfile>`.

## Dependencies
- OCaml `Sys`, lists, and helpers from `Common` such as regex match operators and `spf`.
- External commands `cpp`, `spatch`, and `cat`.

## Integration Points
- Sits in front of build systems that already generate compiler-like argument vectors.
- Bridges C preprocessing and Coccinelle semantic patch execution by converting `foo.c` into `foo.c.i`.

## Risks
- Only `.c` sources are recognized; multi-source commands and C++ cases fail explicitly.
- Flags are filtered narrowly, so preprocessing may miss relevant options beyond `-D` and `-I`.
- All execution uses shell strings, so spaces in filenames are fragile.

## Test/Build Signals
No dedicated tests are present. Expected validation is successful preprocessing plus `spatch` exit status propagation. Failures surface as raised exceptions or the subprocess return code.
