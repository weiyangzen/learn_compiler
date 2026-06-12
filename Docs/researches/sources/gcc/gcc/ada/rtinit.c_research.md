# Research: sources/gcc/gcc/ada/rtinit.c

## Purpose
`rtinit.c` implements `__gnat_runtime_initialize`, the low-level runtime startup hook called from `adainit()`. It handles per-platform runtime one-time setup, especially the substantial MinGW initialization path.

## Important APIs/data structures
- Exported `__gnat_runtime_initialize(int install_handler)`.
- Shared state `__gnat_rt_init_count` and `__gnat_wide_text_translation_required`.
- MinGW helpers `skip_quoted_string`, `skip_argument`, `__gnat_get_argw`, and `append_arg`.
- External globals `gnat_argc`, `gnat_argv`, `ProcListCS`, `ProcListEvt`, and `pSetThreadDescription`.

## Control flow
All variants increment `__gnat_rt_init_count` and return immediately on reentry after the first initialization. Platform branches then do target-specific work:
- MinGW initializes floating-point precision, process-wait synchronization objects, code-page and text-encoding policy from environment variables, converts the Windows command line into UTF-8 `gnat_argv`, optionally expands wildcards, probes `kernel32!SetThreadDescription`, and optionally installs the exception/signal handler.
- BSD/Lynx/VxWorks variants primarily initialize floating-point state and optionally install handlers.
- The generic fallback only handles reference counting and optional handler installation.

## Dependencies
- Includes `raise.h` for handler installation declarations.
- Uses `mingw32.h` plus Windows APIs on MinGW.
- Uses C runtime allocation and string APIs; in `IN_RTS` builds it aliases `xmalloc`/`xrealloc` to plain libc.

## Integration points
- Called from binder-generated Ada initialization.
- Establishes shared global state later consumed by I/O, path conversion, process waiting, and debugging support.
- Pairs with `rtfinal.c` through the same init-count and Win32 synchronization objects.

## Risks
- The MinGW command-line parser and wildcard expansion need to emulate Windows shell semantics closely; mistakes alter user-visible argv behavior.
- Environment-driven encoding policy affects filename and text I/O globally.
- Reentrancy is reference-count based, so any mismatch with finalization creates subtle lifetime bugs.

## Test/build signals
- Build signals are per-platform compilation of each branch.
- Runtime signals include repeated initialization calls, Unicode argv handling, wildcard expansion, code-page selection, text-mode configuration, and successful handler installation when requested.
