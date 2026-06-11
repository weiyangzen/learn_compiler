# Research: sources/bpf-next/tools/testing/selftests/filesystems/devpts_pts.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/devpts_pts.c`
Purpose: verifies `TIOCGPTPEER` behavior across normal `/dev/ptmx`, bind-mounted ptmx, invalid bind mounts, and non-standard `devpts` mount instances.

Important symbols/configuration: terminal helpers `terminal_dup2`, `terminal_set_stdfds`, `login_pty`; symlink inspection via `resolve_procfd_symlink`; main logic in `do_tiocgptpeer()`, `verify_ptmx_bind_mount()`, `verify_invalid_ptmx_bind_mount()`, and `verify_non_standard_devpts_mount()`.

Dependencies/integration: mount namespace isolation, `ioctl(TIOCGPTPEER/TIOCSCTTY)`, `unlockpt`, and direct `/proc/self/fd` link inspection. It is a targeted pty/devpts semantics test.

Risks/study notes: `verify_non_standard_devpts_mount()` unmounts `/dev/pts` and `/dev/ptmx` inside a private namespace, so it assumes enough privilege and isolation. The expected path check is prefix-based, not exact, because procfd symlink strings may vary.
