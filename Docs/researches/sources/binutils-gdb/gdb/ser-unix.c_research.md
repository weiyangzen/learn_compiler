# Research: sources/binutils-gdb/gdb/ser-unix.c

Source group: `group-000353-8ef49a53913c`
Grouped report: `Docs/researches/groups/group-000353-8ef49a53913c_research.md`

## `sources/binutils-gdb/gdb/ser-unix.c`
Purpose: Unix hardwired serial-port backend and shared fd-based primitive read/write helpers.

Important symbols: `hardwire_ttystate` stores `termios`; `hardwire_open/raw/get/set tty state/flush/send_break/setbaudrate/setstopbits/setparity` implement termios-based serial control; `baudtab`, `rate_to_code`, and custom-baud helpers handle standard and arbitrary baud rates across POSIX/Linux/Darwin variants; `hardwire_ops` registers `"hardwire"`; `ser_unix_read_prim` and `ser_unix_write_prim` are reusable low-level fd helpers; `INIT_GDB_FILE` installs the backend and optional `set/show remoteflow`.

Dependencies: `termios`, `ioctl`, optional Linux `BOTHER` / Darwin `IOSSIOSPEED` / POSIX arbitrary-speed support, `ser-base.h`, CLI registration, `scoped_ignore_sigttou`.

Integration role: primary Unix serial-device implementation; also exports reusable raw read/write functions consumed by other Unix transports like `ser-pipe.c`.

Risks: baud-rate support fans out over several compile-time feature probes and host-specific code paths; `hardwire_raw` logs failures but continues; flow-control support depends on optional macros and may vary by host libc/kernel headers.

Study notes: the custom-baudrate logic is ABI/toolchain-sensitive and worth reading carefully if debugging host portability issues.
