# Research: sources/distcc/bench/compiler.py

## Purpose
`compiler.py` defines benchmark compiler scenarios, parses CLI compiler specifications, locates real compiler binaries, and generates wrapper scripts that masquerade as `cc`/`c++` on `PATH`.

## Important APIs/Data Structures
- `STANDARD_CC_NAMES` and `STANDARD_CXX_NAMES` are the generic wrapper names.
- `_find_executable` resolves a compiler path using `which`.
- `CompilerSpec` stores `where`, real compiler paths, wrapper-visible `cc`/`cxx`, `make_opts`, `pump_cmd`, `num_hosts`, `host_opts`, and a display `name`.
- `default_compilers` and `parse_compiler_opt` translate CLI strings like `pump,h10,j20` into `CompilerSpec` instances.
- `prepare_shell_script_farm` emits wrapper scripts and a `masquerade` helper.

## Control Flow
When a compiler option is parsed, the file validates host and job syntax, bounds host usage against `DISTCC_HOSTS`, and selects scenario-specific prefixes and host options. `CompilerSpec.prepare_shell_script_farm` then writes executable shell scripts named `cc`, `gcc`, `c++`, etc., each invoking the real compiler either directly or through `distcc`, and also writes a debugging wrapper that prepends the farm to `PATH`.

## Dependencies
- Standard modules `commands`, `os`, `shutil`, `stat`, `sys`, and `tempfile`.
- `buildutil.count_hosts`.
- External `which`.

## Integration Points
- `benchmark.py` uses this file for CLI scenario parsing.
- `Build.py` uses the emitted shell-script farm to coerce project build systems into the selected distcc mode without editing project makefiles.

## Risks
- Uses Python 2 `commands` and print/exception syntax.
- Wrapper generation assumes simple shell-safe compiler paths and may be brittle on unusual systems.
- The semantics of `where` strings are duplicated between parsing and wrapper generation.

## Test/Build Signals
The benchmark itself is the test signal: successful wrapper creation, expected `PATH` redirection, and correct distcc invocation modes. Parsing failures raise `ValueError` early during CLI processing.
