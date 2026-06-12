# Research: sources/gcc/gcc/cobol/gcobc

## Purpose

`gcobc` is a POSIX shell compatibility wrapper that emulates a subset of GnuCOBOL's `cobc` CLI while actually invoking `gcobol`. Its job is to translate supported `cobc` flags into `gcobol`-compatible arguments, preload user-defined function include files, infer default output names in common modes, and warn or fail for options that have no direct equivalent.

## Important APIs/Data Structures

- Shell variables drive all state:
  - `gcobol` selects the underlying compiler binary, defaulting to a sibling `gcobol`.
  - `copydir`, `includes`, `opts`, `mode`, `cflags`, `dialect`, `output_name`, `pending_arg`, `skip_arg`, and `exit_status` together form the translated command.
  - `udf_default` and `udfdir` determine whether all files in a UDF directory are prepended via repeated `-include`.
- Environment variables are part of the public API:
  - `COBCPY` and `COB_COPY_DIR` map to an include directory.
  - `GCOBCUDF` overrides or disables the automatic UDF include directory.
  - `GCOBOL_TEMPDIR` is exported when `-save-temps` is used.
  - `gcobcx` enables tracing or extra verbosity.
- Helper shell functions define the script's internal behavior:
  - `error()` marks a fatal translation problem by setting `exit_status`.
  - `warn()` emits ignored-option diagnostics.
  - `ignore_arg()` warns and causes the next token to be skipped.
  - `no_warn()` explicitly discards recognized-but-ignored flags.
  - `help()` prints the wrapper's supported option surface.
- The option translation table is the large `case $opt in ... esac` loop. It acts as the script's main dispatch structure for mode selection, pass-through options, rewritten options, ignored options, and fatal incompatibilities.

## Control Flow

1. Startup initializes defaults, including the `gcobol` executable path, optional tracing, copybook include directory, and UDF preload directory. If the chosen UDF directory exists, every regular file under it is appended to `includes` as `-include <file>`.
2. The script initializes command assembly state with `opts="$copydir $includes"`, default `mode=-shared`, and `cflags=-fPIC`.
3. It iterates once over `"$@"`, using `pending_arg` for flags that consume the next token and `skip_arg` for options whose next token should be dropped after a warning.
4. Inside the `case` statement, the script:
   - rewrites a subset of `cobc` options into `gcobol` equivalents, such as `-d` to `-fcobol-exceptions=EC-ALL`, `-fec=*` to `-fcobol-exceptions=EC-*`, and format flags to `-ffixed-form` or `-ffree-form`;
   - switches compilation mode for `-b`, `-c`, `-m`, `-S`, and `-x`;
   - exports temp-directory state for `-save-temps`;
   - categorizes many options as unsupported warnings or silent no-ops;
   - handles `-HELP` and version output as immediate exits.
5. For the first filesystem-existing non-option argument without an explicit `-o`, the script infers `output_name` from the basename and appends `-o <name>` plus `.o` or `.so` depending on `mode`.
6. After parsing, it prepends `-fno-static-call` unless the user explicitly selected `-fstatic-call` or `-fno-static-call`.
7. If any fatal translation error was recorded, the script exits nonzero before invoking the compiler.
8. It expands the accumulated dialect list into repeated `-dialect <name>` flags, optionally echoes the final command for `-echo`, and otherwise replaces itself with `exec $gcobol $mode $dialect $opts`.

## Dependencies

- Runtime dependencies:
  - POSIX shell execution with standard utilities such as `basename`, `pwd`, `sed`, and `awk`.
  - A sibling or environment-selected `gcobol` executable.
  - Optional UDF include directories under `../share/gcobol/udf` or legacy `../share/cobol/udf`.
- File-system dependencies:
  - Existing source-path arguments affect output-name inference because inference only happens when `-e "$opt"` is true.
  - `stdin` compilation is supported by mapping bare `-` to `/dev/stdin`.
- Behavioral dependency on `gcobol`:
  - Unknown options are intentionally passed through and left for `gcobol` to accept or reject.
  - The wrapper assumes `gcobol` understands generated flags such as `-copyext`, `-ffree-form`, `-fcobol-exceptions`, `-V`, and repeated `-dialect` arguments.

## Integration Points

- This script is the command-line migration layer for users or build systems that still invoke `cobc`-style arguments.
- It integrates with copybook lookup by translating `COBCPY` or `COB_COPY_DIR` into `-I...`.
- It integrates with UDF packaging by force-including every file in the configured UDF directory unless `GCOBCUDF=none`.
- It integrates with diagnostics and automation through:
  - `-echo` for dry-run inspection of the translated command line;
  - `gcobcx`/`gcobcx>1` tracing for debugging the wrapper itself;
  - the custom `--version` rewrite, which presents emulated GnuCOBOL version text while sourcing the real version from `gcobol --version`.

## Risks

- The script uses string concatenation rather than structured argument arrays, so filenames or option arguments containing shell-special whitespace are at risk of being split incorrectly when the final `exec` expands `$opts`.
- The check `if [ ! -d "$udfdir" ]` runs before `udfdir` is assigned, so fallback selection depends on an empty or inherited shell variable rather than the intended default path. That makes the initial probe fragile.
- Automatic inclusion of every file in the UDF directory can change compilation behavior implicitly and makes builds sensitive to directory contents and ordering.
- Defaulting `mode=-shared` and `cflags=-fPIC` means executable-oriented invocations depend on later options to clear or override those defaults correctly.
- Output-name inference only triggers for arguments that already exist on disk. Generated paths, response-like patterns, or unusual driver inputs may bypass inference unexpectedly.
- Large portions of the `cobc` option surface are downgraded to warnings or silent ignores, so callers may think a compatibility option took effect when it did not.

## Test/Build Signals

- Built-in smoke-test signals visible from the script:
  - `gcobc -HELP` exercises the wrapper's supported-option documentation.
  - `gcobc -echo ...` prints the translated `gcobol` command without execution, which is the safest way to validate option rewriting.
  - `gcobc --version` verifies the `awk`-based version-emulation path.
- Build-facing signals:
  - The script exits with the underlying `gcobol` process via `exec`, so successful wrapper execution yields direct compiler status codes.
  - Translation-time incompatibilities set `exit_status` and stop before compiler launch, which distinguishes wrapper failures from backend compile failures.
  - Warning output is the only signal for many unsupported flags, so test harnesses need stderr inspection if they want to detect degraded compatibility instead of hard failures.
