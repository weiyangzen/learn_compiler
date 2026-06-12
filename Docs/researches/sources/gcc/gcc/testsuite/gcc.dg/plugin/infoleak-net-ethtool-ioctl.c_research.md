# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/infoleak-net-ethtool-ioctl.c

## Purpose
This is a false-positive regression test derived from Linux `net/ethtool/ioctl.c`. It ensures the analyzer does not complain about an exposure when a user-provided base struct is read, the whole enclosing object is later zeroed, and only the initialized prefix is copied back to userspace.

## Important APIs/Data Structures
`struct ethtool_link_settings` represents the user-visible prefix containing `cmd` and `link_mode_masks_nwords`. `struct ethtool_link_ksettings` wraps that base plus a `lanes` field. Inline `copy_from_user` and `copy_to_user` wrappers gate on `check_copy_size` and lower-level `_copy_from_user`/`_copy_to_user`, closely matching Linux helper layering.

## Control Flow
`ethtool_get_link_ksettings` first copies only `link_ksettings.base` from userspace. If the `link_mode_masks_nwords` field does not match the expected word count, it zeroes the full wrapper object, reinitializes a few base fields, and copies only `sizeof(link_ksettings.base)` back to the user. Because the copied slice is fully initialized after the `memset`, no exposure warning should appear.

## Dependencies
The test is self-contained apart from the external declarations for `check_copy_size` and low-level usercopy helpers. It requires GNU C and analyzer modeling of the inlined `copy_to_user` wrapper under `-std=gnu17 -fanalyzer`.

## Integration Points
This file is a regression guard for analyzer precision around partial-struct copies and nested wrapper types. It is integrated only through a `dg-bogus` expectation on the final `copy_to_user` call.

## Risks
The key risk is losing slice sensitivity: if the analyzer conflates the wrapper and the copied prefix, it may reintroduce the historical false positive. Inline wrappers also make the test somewhat sensitive to call-summary and inlining heuristics.

## Test/Build Signals
The source should compile cleanly with `-fanalyzer` and produce no `-Wanalyzer-exposure-through-uninit-copy` warning on the final `copy_to_user`. There are no runtime checks.

