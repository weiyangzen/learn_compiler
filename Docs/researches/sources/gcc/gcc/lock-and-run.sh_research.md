# Research: sources/gcc/gcc/lock-and-run.sh

## Purpose
`lock-and-run.sh` is a shell-level serialization helper. It acquires a directory-based lock, runs a target program under that lock, and removes the lock on exit. The comment makes its intended use explicit: serialize memory-hungry build steps in `make`.

## Important APIs/data structures
- Positional interface: `lockdir` then `prog`, followed by the program arguments.
- `err()` is the stale-lock recovery helper. It either drops the lock directory or leaves breadcrumbs like `lock-dead.$$` / `lock-nopid.$$`.
- Lock state is represented by the directory itself plus a `pid` file written atomically via `pidT` then `mv`.
- Cleanup is handled by `trap 'rm -rf "$lockdir"' 0`.

## Control flow
The script loops on `mkdir "$lockdir"` until it succeeds. Every 30 seconds it reports wait status. During those checks it reads `lockdir/pid` and uses `kill -0` to determine whether the owner still exists. Missing or dead owners trigger `err()`, which may remove the lock directory even though the file comment warns that this recovery is not race-free. Once the lock is acquired, the script records its PID, echoes the command, runs it, and relies on the exit trap for unlock.

## Dependencies
- POSIX shell environment with `mkdir`, `rm`, `cat`, `kill`, `sleep`, `touch`, `mv`, and `expr`.
- Correct behavior of directory creation as an atomic mutual-exclusion primitive on the host filesystem.

## Integration points
- Intended for build-system recipes that need coarse process serialization without depending on `flock` or GCC internals.
- Independent from `lockfile.cc`; this is a script-side mutex for external orchestration, not an in-process C++ lock wrapper.

## Risks
- The stale-lock breaking path is explicitly documented as not race-free.
- PID-based liveness checks can misidentify owners after PID reuse.
- `rm -rf "$lockdir"` is safe only if the caller controls the lock path carefully.
- The wrapped program is executed directly, not via `exec`, so shell-level behavior remains in play until exit.

## Test/build signals
- User-visible stderr status messages every 30 seconds are the main runtime observability signal.
- Failure modes show up as hung builds, repeated stale-lock messages, or unexpected lock removal.
- Portability depends on shell and filesystem semantics rather than GCC-specific tests.
