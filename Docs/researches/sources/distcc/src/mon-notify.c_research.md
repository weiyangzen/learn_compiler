# Research: sources/distcc/src/mon-notify.c

## Purpose
- Implements optional filesystem-change notification wiring for distcc monitors so they can be awakened when state files change.

## Important APIs/Data Structures
- Exports `dcc_mon_setup_notify` and defines the signal handler `dcc_mon_siginfo_handler`.
- Uses a small internal pipe as the notification channel.

## Control Flow
- `dcc_mon_setup_notify` installs a signal handler, creates a pipe, makes the read end nonblocking, opens the distcc state directory, and attempts to enable directory notifications.
- `dcc_mon_siginfo_handler` writes a single byte to the pipe whenever the notification signal arrives.

## Dependencies
- Depends on `mon.h`, `netutil.h` for nonblocking setup, and unlisted state-directory helpers.
- Uses Linux-style `F_NOTIFY` support when available.

## Integration Points
- Designed to complement `dcc_mon_poll` by providing a wakeup mechanism for monitor event loops.
- The pipe output is meant to be folded into `select`/`poll` sets by monitor programs.

## Risks
- Signal-handler design is intentionally minimal but still depends on platform-specific notification semantics.
- The feature is optional and partially disabled in `mon.h`, which suggests maturity or usefulness concerns.
- Dropped bytes on a full pipe are tolerated, so notifications are lossy by design.

## Test/Build Signals
- Feature-gated and platform-specific; buildability depends on kernel/header support.
- Presence of this file alongside the disabled declaration in `mon.h` is a signal that the feature exists but is not a primary interface.
