# Research: sources/gcc/config/plugins.m4

## Purpose
`plugins.m4` provides a lighter-weight plugin capability switch than `gcc-plugin.m4`, mainly for directories that only need to know whether plugin support is conceptually available on the host.

## Important APIs/Data Structures
Its macro `AC_PLUGINS` uses `maybe_plugins`, `plugins`, `AC_CHECK_HEADERS` for `dlfcn.h` and `windows.h`, `AC_ARG_ENABLE([plugins])`, and `AC_SEARCH_LIBS([dlsym], [dl])`.

## Control Flow
The macro first infers whether the host might support plugins by checking for dynamic-loading headers. It then parses `--enable-plugins`; an explicit enable on a host without those headers becomes a configure error, while the default inherits `maybe_plugins`. If plugins remain enabled, it searches for `dlsym` in `libdl`.

## Dependencies
This file depends on header-level detection of dynamic loading and on the presence of `dlsym` or an equivalent symbol provider.

## Integration Points
`largefile.m4` uses `AC_PLUGINS` when balancing Solaris large-file policy against plugin requirements. Other configure fragments can use its `plugins` shell variable as a simple host capability gate.

## Risks
The probe is intentionally shallow: header presence and `dlsym` availability do not guarantee full plugin viability, which is why `gcc-plugin.m4` performs much stronger checks later.

## Test/Build Signals
Signals are the inferred or explicit `plugins=yes|no` outcome and any configure error about hosts that do not support `dlopen`. A found `-ldl` is a positive secondary signal.
