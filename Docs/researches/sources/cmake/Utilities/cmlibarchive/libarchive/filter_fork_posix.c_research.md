# Research: sources/cmake/Utilities/cmlibarchive/libarchive/filter_fork_posix.c

## Purpose
This file implements libarchive's POSIX child-process spawning helper. It launches an external command with pipes connected to the child's stdin and stdout, exposes the parent's pipe ends as nonblocking descriptors, and provides a simple readiness wait helper.

## Important APIs/Data Structures
- `__archive_create_child(const char *cmd, int *child_stdin, int *child_stdout, pid_t *out_child)`: main spawn routine.
- `__archive_check_child(int in, int out)`: readiness wait helper based on `poll`, `select`, or `sleep`.
- `struct archive_cmdline`: parsed command representation from `archive_cmdline_private.h`, containing `path` and `argv`.
- POSIX spawn helpers: `posix_spawnattr_t`, `posix_spawn_file_actions_t` when `HAVE_POSIX_SPAWNP` is usable.

## Control Flow
1. The whole file is enabled only when pipes, `fcntl`, and at least one spawn primitive (`fork`, `vfork`, or `posix_spawnp`) are available.
2. `__archive_create_child` allocates and parses the command line with `__archive_cmdline_parse`.
3. It creates stdin/stdout pipes and repairs unlucky descriptor collisions where a pipe endpoint equals standard input or standard output.
4. If `HAVE_POSIX_SPAWNP` survives the macro checks, it builds spawn attributes and file actions, duplicates the desired pipe ends to fd 0 and 1, closes inherited ends, and executes `posix_spawnp`.
5. Otherwise it falls back to `vfork` or `fork`, duplicates pipe ends in the child, closes extra fds using `closefrom`, `close_range`, or a `_SC_OPEN_MAX` loop, and calls `execvp`.
6. On success, the parent closes the child's ends, marks its retained descriptors nonblocking with `fcntl`, frees the parsed command line, and returns `ARCHIVE_OK`.
7. On failure, the function unwinds through labeled cleanup blocks, closes any opened descriptors, frees command-line state, and returns `ARCHIVE_FAILED`.
8. `__archive_check_child` waits indefinitely for readability/writability using `poll` if available, `select` otherwise, or a one-second sleep as a last fallback.

## Dependencies
- Feature macros from platform config: `HAVE_PIPE`, `HAVE_FCNTL`, `HAVE_FORK`, `HAVE_VFORK`, `HAVE_POSIX_SPAWNP`, `HAVE_POLL`, `HAVE_SELECT`, `HAVE_CLOSEFROM`, `HAVE_CLOSE_RANGE`.
- `archive_cmdline_private.h` for safe command parsing.
- POSIX headers for pipes, spawn, polling, file descriptors, and process control.

## Integration Points
- Called by libarchive filters that need to feed data to or read data from an external compression or transformation command.
- Nonblocking descriptors and `__archive_check_child` fit the broader libarchive event loop style where the caller decides when to push or pull bytes.
- The descriptor-closing logic is important for preventing unrelated open fds from leaking into spawned helper programs.

## Risks
- The spawn path is heavily feature-dependent; `HAVE_POSIX_SPAWNP` is explicitly disabled in some configurations because close-on-exec semantics are insufficient, so behavior varies significantly across systems.
- The `vfork` fallback is efficient but fragile; child-side code must stay minimal before `execvp`, which this implementation mostly respects.
- `__archive_check_child` does not inspect `poll`/`select` results in detail; it only blocks until some activity or error occurs, leaving nuanced handling to callers.
- Child exit status is not handled here; callers only get I/O descriptors and a child identifier.

## Test/Build Signals
- Build signals come from the feature matrix: compiling both the `posix_spawnp` path and the `fork`/`vfork` path across platforms is useful.
- Functional tests should cover command parsing, stdin/stdout round trips, descriptor nonblocking behavior, and failure cleanup on missing commands.
- Systems with `poll`, `select`, and neither should all exercise `__archive_check_child`'s alternative implementations.
