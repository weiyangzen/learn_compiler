# Research: sources/distcc/src/cpp.c

## Purpose
`cpp.c` encapsulates the client-side decision to run the preprocessor locally and, if needed, spawn it into a temporary file before remote compilation.

## Important APIs/Data Structures
- `dcc_cpp_maybe(char **argv, char *input_fname, char **cpp_fname, pid_t *cpp_pid)`: the only public function.
- It uses derived temporary filenames from `dcc_make_tmpnam()`, action rewriting via `dcc_set_action_opt()`, and local-argument stripping via `dcc_strip_dasho()`.

## Control Flow
If the input is already preprocessed, the function simply duplicates the input filename and returns without spawning anything. Otherwise it computes the preprocessed-file extension, allocates a temp output path, strips `-o` from the compiler invocation, rewrites the action to `-E`, and spawns the preprocessor with stdout redirected into the temp file. The caller receives both the temp filename and the child PID so preprocessing can overlap with network connection setup.

## Dependencies
The function depends on filename helpers, temp-file creation, argument-rewrite helpers from `arg.c`, and process-spawning helpers from `exec.h`.

## Integration Points
`compile.c` calls this when the selected host requires client-side preprocessing. The ownership and child-process contract feed directly into the later remote-send and child-collection logic.

## Risks
Comments note known corner cases around `-MD -E -o` behavior across compilers. The function leaks the rewritten `cpp_argv` by design or omission, which is not catastrophic for short-lived client processes but is still a maintenance smell. Correctness depends on `dcc_strip_dasho()` and `dcc_set_action_opt()` recognizing the same command-line structure as `dcc_scan_args()`.

## Test/Build Signals
Important signals are successful preprocessing of ordinary source files, no-op behavior for already preprocessed inputs, and compatibility with compilers that dislike `-E -o` combinations.
