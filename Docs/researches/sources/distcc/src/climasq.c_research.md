# Research: sources/distcc/src/climasq.c

## Purpose
`climasq.c` supports masquerade mode, where `distcc` is invoked through symlinks named like real compilers. Its job is to trim the front of `PATH` so a subsequent compiler lookup does not recurse back into the masquerading distcc executable.

## Important APIs/Data Structures
- `dcc_support_masquerade(char *argv[], char *progname, int *did_masquerade)`: the single public function.
- Internal temporary values track the original `PATH`, the directory to remove, and a constructed probe path for finding the compiler entry.

## Control Flow
The function inspects `PATH`, determines which path component corresponds to the masquerading distcc directory, and then calls `dcc_set_path()` with only the suffix that follows that component. If no match is found it leaves `PATH` unchanged and reports `did_masquerade = 0`.

## Dependencies
It depends on `dcc_abspath()` and `dcc_set_path()` from utility code, tracing, exit codes, and standard string and `access()` calls.

## Integration Points
`distcc.c` uses this routine when the executable basename is not `distcc`, meaning the client was invoked as `cc`, `gcc`, or another compiler alias through the masquerade mechanism.

## Risks
Matching is heuristic and comments acknowledge false positives or missed matches with symlinks, duplicate slashes, or unusual path layouts. Since it rewrites `PATH`, any mistake can change which real compiler binary is executed.

## Test/Build Signals
Key signals are successful non-recursive compiler execution in masquerade mode and unchanged behavior in explicit `distcc ...` mode. Tests should cover both explicit path invocations and plain basename lookup on `PATH`.
