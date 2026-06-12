# Research: sources/gcc/gcc/config/vms/vms-ld.c

## Purpose
`vms-ld.c` is a Unix-like linker wrapper for OpenVMS. It translates GCC/Unix-style linker arguments into VMS `LINK` command syntax, resolves `-l` libraries across VMS-compatible extensions, generates a temporary options file for long argument lists and metadata directives, optionally applies post-link image flags, and executes the native linker.

## Important APIs/Data Structures
- Global mode/config flags:
  - `ld_nocall_debug`, `ld_mkthreads`, `ld_upcalls`
  - `verbose`, `save_temps`, `inhibit_exec`, `debug`, `staticp`, `share`
- Command accumulation:
  - `link_cmd_maxlen`, `link_cmd`, `link_cmd_len`
  - `sharebasename`, `exefullfilename`, `exefilename`
  - `search_dirs`, `search_dirs_len`
- Helpers:
  - `startswith`
  - `addarg`
  - `is_regular_file`
  - `to_host_file_spec`
  - `locate_lib`
  - `expand_lib`
  - `preprocess_args`
  - `process_args`
  - `maybe_set_link_compat`
  - `set_exe`
- VMS-only logical-name descriptor structures:
  - `Descriptor`
  - `struct lst`
  - `item_lst1`, `item_lst2`

## Control Flow
- `main` begins by reading environment variables that toggle linker behavior and by computing the current working directory plus device prefix.
- `maybe_set_link_compat` optionally consults VMS logical names `GCC_LD_SYS$LIBRARY` and `GCC_LD_LINK`; when defined on VMS, it redefines `SYS$LIBRARY` or `LINK` in the process logical-name tables for compatibility control.
- `addarg ("$ link")` seeds the command line.
- `preprocess_args` scans once for `-shared` and `-o`, deciding whether to emit `/share=` or `/exe=` and deriving `sharebasename` for later debug symbol-vector generation.
- `process_args` scans again for flags that affect wrapper-global state, such as `-L`, `-g`, `-map`, `-save-temps`, and `--noinhibit-exec`.
- `main` then creates an `.opt_tmpfile` and emits:
  - identification directives,
  - resolved `-l` libraries with `/library` or `/shareable`,
  - contents of `@response` files,
  - copied `.opt` files,
  - raw VMS switches,
  - ordinary object/shareable/library filenames.
- Special handling records paths for `vms-dwarf2.o` and `vms-dwarf2eh.o` so the options file can later cluster or collect DWARF sections into ordered output.
- The wrapper always emits `PSECT_ATTR=LIB$INITIALIZE,GBL`, appends the temp options file to the `LINK` command as `/opt`, and executes the command with `system`.
- After linking, optional `set_exe` calls apply image flags like `nocall_debug`, `mkthreads`, or `upcalls`.
- Cleanup removes the temp options file unless `-save-temps` was requested, and it optionally deletes the output image on failure when `inhibit_exec` remains enabled.

## Dependencies
- Standard C/POSIX functions: `getcwd`, `stat`, `fopen`, `fgets`, `remove`, `system`, `snprintf`, string utilities.
- `libiberty` allocation helpers like `XRESIZEVEC`, `xmalloc`, and `xstrdup`.
- `safe-ctype.h` for case conversion.
- On VMS hosts, logical-name services such as `SYS$TRNLNM` and `SYS$CRELNM`, plus `decc$to_vms`.

## Integration Points
- Replaces or fronts the linker phase in GCC toolchains targeting OpenVMS.
- Cooperates with GCC-produced objects like `vms-dwarf2.o` and `vms-dwarf2eh.o` by emitting linker directives that cluster debug and EH sections.
- Interacts with VMS image post-processing through `gnu:[bin]set_exe`.
- Shares path conversion and host adaptation patterns with `vms-ar.c`.

## Risks
- The wrapper has a large amount of argument-shape inference, especially for Unix paths versus VMS switches, response files, `.opt` files, and libraries; ambiguous inputs can be misclassified.
- It relies on fixed-size local buffers in several places (`cwdev`, `allargs`, small read buffers for copied option files), so unusually long paths or directives are a maintenance hazard.
- Correctness of debug/EH clustering depends on filename matching for `vms-dwarf2*.o`, which is brittle.
- Output deletion behavior on failure is intentional but potentially surprising if wrapper status handling diverges from user expectations.

## Test/Build Signals
- Build signal: the file is designed to compile on non-VMS hosts for syntax checking, but VMS-specific branches require OpenVMS to exercise fully.
- Functional signals:
  - `-lfoo` should resolve to `.exe`, `.a`, or `.olb` according to `staticp`.
  - `-shared`, `-o`, and `-map` should affect the emitted `LINK` qualifiers.
  - `@response` files and `.opt` files should be copied into the temporary options file correctly.
- Debugging signal: `-g` combined with `vms-dwarf2.o` / `vms-dwarf2eh.o` should add the expected `cluster` and `collect` records.
- Failure signal: unsuccessful link status should remove the output image unless `--noinhibit-exec` is present.
