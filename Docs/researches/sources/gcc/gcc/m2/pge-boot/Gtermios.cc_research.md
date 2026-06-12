# Research: sources/gcc/gcc/m2/pge-boot/Gtermios.cc

## Purpose
Provides the hand-written C bridge between GNU Modula-2 bootstrap code and the host `termios` API. It wraps allocation, attribute fetch/store, baud-rate helpers, flow-control constants, and per-flag/per-control-character access behind stable `termios_*` entry points.

## Important APIs/data structures
- `termios_InitTermios` / `termios_KillTermios`: allocate and free an opaque `struct termios`.
- `termios_tcgetattr`, `termios_tcsetattr`, `termios_cfget*`, `termios_cfset*`, `termios_cfmakeraw`, `termios_tc*`: direct libc wrappers.
- `termios_GetFlag` / `termios_SetFlag`: large switch tables mapping `termios_Flag` enum values onto `c_iflag`, `c_oflag`, `c_cflag`, and `c_lflag` bits.
- `termios_GetChar` / `termios_SetChar`: map `termios_ControlChar` values onto `c_cc[]`.
- Local enums `ControlChar` and `Flag`: implementation-side mirrors of the public enum ordering in `Gtermios.h`.

## Control flow
- Initialization/finalization hooks `_M2_termios_init` and `_M2_termios_fini` are no-ops.
- Allocation zero-fills a fresh `struct termios`.
- Simple wrappers cast the opaque pointer and forward to libc.
- Flag and character accessors use exhaustive `switch` dispatch with `#if defined(...)` guards, returning `false` when the host platform lacks a requested symbol.
- `doSetUnset` centralizes bit mutation for `SetFlag`.

## Dependencies
- Includes `config.h`, `system.h`, `gm2-libs-host.h`, and `Gtermios.h`.
- Uses host `termios.h` conditionally and many platform macros such as `IGNBRK`, `B9600`, `VINTR`, `TCOOFF`, and `TCSAFLUSH`.

## Integration points
- Pairs with `Gtermios.h`, which exposes the ABI to generated/bootstrap Modula-2 code.
- The `main.cc` bootstrap scaffold calls `_M2_termios_init` / `_M2_termios_fini`.
- Relies on host configuration headers to decide which flags and control characters are supported.

## Risks
- Public and private enum ordering must remain identical; drift would corrupt flag lookups.
- Behavior is platform-fragmented by extensive `#if defined(...)` checks, so unsupported flags silently report `false`.
- `InitTermios` does not check `malloc` failure.

## Test/build signals
- The file is compiled as part of the bootstrap runtime and is gated by configure-time host feature macros.
- No self-tests appear here; the main build signal is successful compilation across host `termios` variants and correct linking with `Gtermios.h`.
