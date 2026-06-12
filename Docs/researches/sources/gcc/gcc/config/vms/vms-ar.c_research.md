# Research: sources/gcc/gcc/config/vms/vms-ar.c

## Purpose
`vms-ar.c` implements a wrapper that presents a Unix-like `ar` interface on OpenVMS and translates it into VMS `library` command invocations. It handles replace/create/extract/verbose modes, performs Unix-to-VMS path conversion, and writes a temporary command file to avoid command-line length limits.

## Important APIs/Data Structures
- Global argument state:
  - `lib_arg_max`, `lib_args`, `lib_arg_index`: growable argument list for library subcommands.
  - mode flags: `replace_mode`, `create_mode`, `extract_mode`, `verbose_mode`.
  - `modecmd[32]`, `libname[256]`: command qualifier buffer and archive name.
- Helpers:
  - `to_host_file_spec`: converts Unix-style file specs to VMS syntax using `decc$to_vms` on VMS hosts.
  - `is_regular_file`: `stat`-based regular-file test.
  - `addarg`: grows `lib_args` with `XRESIZEVEC`.
  - `usage`: prints supported command shapes.
- Temporary command file constants: `TEMP_FILE`, `SUFFIX`, and `mkstemps` usage.

## Control Flow
- `main` starts by parsing either compatibility syntax (`ar rcv archive ...`) or option syntax (`ar -r -c -v archive ...`).
- It validates requested mode flags and prints usage/help for `--help`.
- For extract mode:
  - resolves the archive path,
  - falls back from `.a` to `.olb` if needed,
  - stores the translated archive path as the first library argument.
- For non-extract modes it records the output archive in `libname`.
- It builds `modecmd` based on `replace_mode`, `create_mode`, and `extract_mode`.
- Remaining operands are added:
  - extract mode strips `.obj` and quotes module names,
  - other modes translate filenames to host syntax.
- It creates a temporary `.com` file and emits one or more `$ library ...` commands, splitting long lists across continuation lines.
- Finally it executes the command file via `system("@tempfile")`, removes the temp file, and exits with the spawned status.

## Dependencies
- Standard C/POSIX functions: `stat`, `mkstemps`, `fdopen`, `system`, `remove`, `strlen`, `strcpy`, `strcmp`.
- `libiberty` allocation helpers such as `XRESIZEVEC`, `xmalloc`, and `xstrdup`.
- On VMS hosts, relies on `decc$to_vms` and the expected `library` command syntax.

## Integration Points
- Serves as a command-line compatibility layer for build systems expecting `ar`.
- Consumes Unix-style archive names (`.a`) but interoperates with native VMS object libraries (`.olb`).
- Shares the same Unix-to-VMS path translation pattern seen in `vms-ld.c`.

## Risks
- `modecmd` is assembled by repeated `strcat` calls and assumes the qualifier set stays small.
- Argument splitting relies on a fixed `maxoutlen` heuristic rather than querying VMS limits dynamically.
- Path translation uses static buffers under VMS-specific code paths, so concurrent reuse inside the same process would be unsafe if the design ever changed from single-threaded execution.
- Exit status is passed through from `system`, which may not match GNU `ar` conventions exactly.

## Test/Build Signals
- Build signal: should compile on non-VMS hosts for syntax checking, but full behavior requires VMS runtime facilities.
- Functional signals:
  - `-x` should accept both `.a` and `.olb` archives.
  - module extraction should drop `.obj` suffixes in generated `library/extract` requests.
  - long file lists should produce multiple commands in the temp `.com` file.
- Compatibility signal: invalid options should exit with the VMS-specific fatal code and print targeted error text.
