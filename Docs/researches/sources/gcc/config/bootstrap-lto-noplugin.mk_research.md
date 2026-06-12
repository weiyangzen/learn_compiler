# Research: sources/gcc/config/bootstrap-lto-noplugin.mk

## Purpose
`bootstrap-lto-noplugin.mk` enables LTO bootstrap mode on hosts that do not support the linker plugin.

## Important APIs/data structures
It adds `-flto=jobserver -frandom-seed=1 -ffat-lto-objects` to `STAGE2_CFLAGS` and `STAGE3_CFLAGS`, enables `-flto=jobserver -frandom-seed=1` for profile/train/feedback stages, and sets `do-compare = /bin/true`.

## Control flow
The fragment opts into fat LTO objects for stage2/stage3 so linking can proceed without plugin assistance, and it disables compare checks entirely.

## Dependencies
It depends on GCC LTO support but intentionally avoids requiring plugin-enabled linkers.

## Integration points
Selected through `BUILD_CONFIG` when a host cannot use the normal slim-LTO wrapper-tool path.

## Risks
Fat LTO objects are larger and slower than plugin-backed slim LTO, and disabled compare means reduced validation coverage.

## Test/build signals
Signals are compile lines with `-ffat-lto-objects` and the absence of compare-lto steps.
