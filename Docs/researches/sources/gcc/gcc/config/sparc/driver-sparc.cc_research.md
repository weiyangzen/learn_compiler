# Research: sources/gcc/gcc/config/sparc/driver-sparc.cc

## Purpose
This file provides SPARC driver-side CPU autodetection for `-mcpu=native` and `-mtune=native`.

## Important APIs/Data Structures
- Static translation table `cpu_names[]`, mapping host CPU brand strings to GCC SPARC CPU names.
- Exported driver hook `host_detect_local_cpu`.
- Host OS probes using Solaris `kstat` or Linux `/proc/cpuinfo`.

## Control Flow
`host_detect_local_cpu` validates whether the spec asked for `cpu` or `tune`, detects the host CPU brand through Solaris `kstat` or Linux text parsing, looks it up in `cpu_names`, and returns a synthesized option string like `-mcpu=ultrasparc3` or `-mtune=niagara4`. If detection fails, it returns `NULL`, causing the native option to be dropped.

## Dependencies
The file depends on GCC driver string helpers like `concat`, OS-specific host interfaces, and the surrounding target specs that reference `%:local_cpu_detect(...)`.

## Integration Points
Linux and Solaris SPARC headers install this hook through `EXTRA_SPEC_FUNCTIONS` and `DRIVER_SELF_SPECS`, so the GCC driver invokes it while expanding `-mcpu=native` or `-mtune=native`.

## Risks
Detection is based on hard-coded brand strings and platform-specific host data sources, so new CPUs or branding changes can silently degrade to no substitution. The function affects only the driver, which can make failures appear as unexpectedly generic code generation rather than obvious errors.

## Test/Build Signals
Relevant signals include driver tests for native option expansion on supported SPARC hosts and build portability checks ensuring Solaris `kstat` and Linux `/proc/cpuinfo` branches still compile. Manual inspection of `gcc -### -mcpu=native` is also a strong behavioral check.
