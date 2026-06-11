# Research: sources/binutils-gdb/gnulib/import/sys_select.in.h

Source group: `group-000427-d99e967463ee`
Grouped report: `Docs/researches/groups/group-000427-d99e967463ee_research.md`

## `sources/binutils-gdb/gnulib/import/sys_select.in.h`
- Purpose: heavy portability wrapper for `<sys/select.h>` and related `select`/`pselect` declarations.
- Important symbols/configuration: complex recursion guards for OSF/1, Solaris, Cygwin, OpenBSD, IRIX; feature flags `@GNULIB_PSELECT@`, `@GNULIB_SELECT@`, `@REPLACE_*@`, `@HAVE_WINSOCK2_H@`.
- Dependencies/integration: coordinates `<sys/types.h>`, `<sys/time.h>`, `<signal.h>`, and `<winsock2.h>`; redefines `FD_ISSET` on Windows via local `rpl_fd_isset`.
- Risks/study notes: inclusion order is critical and intentionally platform-specific; this header also poisons socket APIs if `<sys/socket.h>`/`<unistd.h>` were not included first, so misuse becomes compile-time failures or warnings rather than silent ABI mismatches.
