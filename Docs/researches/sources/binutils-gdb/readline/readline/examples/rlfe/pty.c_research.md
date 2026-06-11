# Research: sources/binutils-gdb/readline/readline/examples/rlfe/pty.c

Source group: `group-000589-44c008713e59`
Grouped report: `Docs/researches/groups/group-000589-44c008713e59_research.md`

## `sources/binutils-gdb/readline/readline/examples/rlfe/pty.c`
- PTY backend implementation for `rlfe`. It abstracts “open a master PTY and return the matching slave name” across many Unix families.
- Important symbols: exported `OpenPTY(char **)` and `InitPTY(int)`, internal `initmaster(int)`, globals `pty_preopen`, `PtyName`, `TtyName`, and external `eff_uid`. Compile-time selection is driven by `HAVE_SVR4_PTYS`, `HAVE_GETPT`, `HAVE_OPENPTY`, `HAVE_DEV_PTC`, `PTYRANGE0/1`, and OS predefines.
- Dependencies: `config.h`, `screen.h` -> `os.h`, `extern.h`, tty/ioctl headers, and runtime libc/PTM APIs such as `ptsname`, `grantpt`, `unlockpt`, `openpty`, `_getpty`, `ttyname`, `access`, `ioctl`.
- Integration role: `rlfe.c` uses `OpenPTY` to allocate the PTY pair backing the child shell/session, and `InitPTY` to push STREAMS modules on SVR4-like systems.
- Risks: multiple code paths use fixed 32-byte path buffers and `strcpy`/`strncpy`; several implementations temporarily change `SIGCHLD` disposition; legacy platform branches are hard to test; the fallback BSD scanner depends on filesystem naming patterns and access checks.
- Study notes: the file is structured as mutually exclusive backend blocks guarded by `PTY_DONE`. The default BSD loop is the fallback; SVR4 PTMX and `openpty` are the more modern paths.
