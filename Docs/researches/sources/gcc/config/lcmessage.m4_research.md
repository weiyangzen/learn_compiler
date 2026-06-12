# Research: sources/gcc/config/lcmessage.m4

## Purpose
`lcmessage.m4` checks whether the system exposes the `LC_MESSAGES` locale category used by gettext-style message localization.

## Important APIs/Data Structures
The macro `AM_LC_MESSAGES` caches `am_cv_val_LC_MESSAGES` and defines `HAVE_LC_MESSAGES` if a simple link test against `<locale.h>` succeeds.

## Control Flow
It runs `AC_TRY_LINK` with a program that returns `LC_MESSAGES`. If the symbol links, the cache variable is `yes` and the define is emitted; otherwise the feature is considered absent.

## Dependencies
The file depends only on the C library headers and linker exposing `LC_MESSAGES`.

## Integration Points
NLS-related code can use `HAVE_LC_MESSAGES` to decide whether it can switch message catalogs independently of other locale categories.

## Risks
This is a narrow symbol-existence test and does not verify deeper locale behavior. Some platforms may provide the constant but still have incomplete message-locale semantics.

## Test/Build Signals
The configure probe `checking for LC_MESSAGES` is the relevant signal. A positive result produces `HAVE_LC_MESSAGES`.
