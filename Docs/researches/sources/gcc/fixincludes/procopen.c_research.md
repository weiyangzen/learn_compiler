# Research: sources/gcc/fixincludes/procopen.c

## Purpose
`procopen.c` provides low-level child-process plumbing for `fixincludes`. It opens one-way or two-way pipes around shell commands or helper executables, giving higher layers a consistent way to chain fix filters together.

## Important APIs/Data Structures
- `chain_open(int stdin_fd, tCC **pp_args, pid_t *p_child)`: spawns a child whose stdin comes from `stdin_fd` and returns a new fd for the child’s stdout.
- `proc2_open(t_fd_pair *p_pair, tCC **pp_args)`: constructs a bidirectional fd pair around a child process.
- `proc2_fopen(t_pf_pair *pf_pair, tCC **pp_args)`: same as `proc2_open`, but promotes the fds to `FILE *`.
- `t_fd_pair` and `t_pf_pair` are declared in `server.h`.

## Control Flow
1. `chain_open` creates a stdout pipe, chooses a shell/program if no command is specified, then forks.
2. Parent closes the appropriate pipe ends, optionally stores the child pid, and returns the read side.
3. Child remaps `stdin_fd` to stdin and the new pipe to stdout, then `execvp`s the target program.
4. `proc2_open` first creates a bidirectional pipe and then delegates the stdout side to `chain_open`.
5. `proc2_fopen` wraps the resulting fds with `fdopen`.

## Dependencies
- Includes `fixlib.h` and `server.h`.
- Uses `pipe`, `fork`, `dup2`, `close`, `execvp`, `fdopen`, `getenv`, and `xstrerror`.
- Depends on portability constants and macros from `fixlib.h`, especially `NOPROCESS`, `NULLPROCESS`, `STDIN_FILENO`, and `STDOUT_FILENO`.

## Integration Points
- `fixincl.c::start_fixer` uses `chain_open` to build a filter pipeline for non-replacement fixes.
- `server.c` uses `proc2_fopen` to maintain the persistent shell server.
- The default shell lookup mirrors the server shell behavior when no command vector is provided.

## Risks
- Fork/exec failure is fatal in the child path and can abort the whole pipeline.
- The implementation assumes POSIX pipe/fork semantics and is therefore a portability boundary.
- Mismanaging file descriptor ownership here would break the entire chained-fix data path or leak zombies.

## Test/Build Signals
- Build signal is successful compilation/linking on platforms with the required POSIX process APIs.
- Runtime signals include `Error <n>: Could not execvp(...)` and upstream fork retry logic in `fixincl.c`.
- `fixincl -v` and real fix application both depend on this file when `SEPARATE_FIX_PROC` is not used.
