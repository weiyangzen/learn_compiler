# Research: sources/gcc/gcc/ada/sysdep.c

## Purpose
This file concentrates GNAT runtime OS-dependent helpers that do not fit narrower subsystems: file text/binary mode switching, terminal character input, timezone offset queries, VxWorks task options, Linux capabilities checks, Windows startup parameter helpers, and assorted portability wrappers.

## Important APIs/data structures
- File-mode APIs: `__gnat_set_binary_mode`, `__gnat_set_text_mode`, `__gnat_set_mode`, and `__gnat_text_translation_required`.
- TTY/input helpers: `__gnat_ttyname`, `getc_immediate`, `getc_immediate_nowait`, `getc_immediate_common`.
- Time and platform helpers: `__gnat_localtime_tzoff`, `__gnat_invalid_tzoff`, `__gnat_is_windows_xp`, `__gnat_get_stack_bounds`, `__gnat_name_case_equivalence`.
- Platform-specific helpers include `__gnat_get_task_options`, `__gnat_is_file_not_found_error`, and `__gnat_has_cap_sys_nice`.

## Control flow
- The file is almost entirely partitioned by target macros, selecting Windows/DOS behavior, Unix no-op behavior, VxWorks-specific paths, Android shims, and Linux capability probing.
- Immediate character input temporarily reconfigures terminal mode on Unix, uses `getch`/`kbhit` on MinGW, and uses `select`/`ioctl` on VxWorks before falling back to `fgetc`.
- Timezone offset logic has separate implementations for MinGW, Lynx, classic Unix families, VxWorks, and `tm_gmtoff` hosts.
- Linux capability detection uses weak references to libcap symbols so binaries still link when libcap support is absent.

## Dependencies
- Pulls in a wide OS surface: `windows.h`, `termios.h`, `taskLib.h`, `selectLib.h`, `sys/capability.h`, `adaint.h`, and many libc headers.
- Uses runtime soft links `system__soft_links__lock_task` / `unlock_task` when timezone logic needs serialization.
- Depends on Ada-side constants such as `__gnat_current_ccs_encoding` and runtime conventions for content encoding numeric values.

## Integration points
- Built as `sysdep.o` in the Ada GCC-interface makefile and linked into libgnat (`Makefile.rtl` lists it among runtime objects).
- Supports higher Ada packages for directories, calendar/timezone, terminal I/O, tasking, and file handling.
- VxWorks task option logic is used by `s-taprop.adb`; stack-bound helpers are used by tasking/runtime code on Windows.

## Risks
- The file encodes many platform quirks and duplicated numeric protocol assumptions; drift between Ada enums and C `switch` statements would be easy to introduce.
- Several code paths are explicitly hard to automate-test, especially terminal raw-mode behavior and capability checks.
- Environment parsing on VxWorks mutates the `TIMEZONE` string in place, which assumes writable storage.
- Weak-symbol capability logic degrades silently to "no capability", which is safe but can mask mislinking.

## Test/build signals
- `sources/gcc/gcc/ada/gcc-interface/Makefile.in` builds `sysdep.o`; `Makefile.rtl` includes it in `LIBGNAT_OBJS`.
- The source itself notes that some Linux capability code should be tested manually because automated testing does not exercise it.
- Successful runtime builds across Windows, Unix, VxWorks, and Android configurations are the main validation signal.
