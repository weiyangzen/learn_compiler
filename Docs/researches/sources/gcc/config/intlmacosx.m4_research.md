# Research: sources/gcc/config/intlmacosx.m4

## Purpose
`intlmacosx.m4` detects whether gettext on macOS should link against CoreFoundation and whether locale-preference APIs are available for better native language selection.

## Important APIs/Data Structures
The macro `gt_INTL_MACOSX` probes `CFPreferencesCopyAppValue` and `CFLocaleCopyPreferredLanguages`, caches the results in `gt_cv_func_*`, defines `HAVE_CFPREFERENCESCOPYAPPVALUE` and `HAVE_CFLOCALECOPYPREFERREDLANGUAGES`, and exports `INTL_MACOSX_LIBS`.

## Control Flow
Configure performs two `AC_LINK_IFELSE` checks, temporarily adding `-Wl,-framework -Wl,CoreFoundation` to `LIBS`. If either symbol links, the corresponding define is emitted and `INTL_MACOSX_LIBS` is set so later gettext links can include CoreFoundation.

## Dependencies
The file depends on the Apple CoreFoundation framework and on the linker accepting framework flags in the current toolchain mode.

## Integration Points
`gettext.m4` calls this macro so NLS link lines can include `INTL_MACOSX_LIBS` when system `libintl` needs CoreFoundation support.

## Risks
Framework detection is link-only and does not verify runtime availability or ABI nuances. Non-Apple environments that emulate macOS flags poorly could misreport support.

## Test/Build Signals
Positive configure signals are successful checks for the two CoreFoundation functions and a non-empty `INTL_MACOSX_LIBS`. Failures leave the variable empty without forcing configuration to stop.
