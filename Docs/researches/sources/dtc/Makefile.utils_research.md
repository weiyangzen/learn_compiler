# Research: sources/dtc/Makefile.utils

## Purpose
Declares source/object manifests for dtc utility programs other than the main compiler: `fdtdump`, `fdtget`, `fdtput`, and `fdtoverlay`.

## Important APIs/Data Structures
- `FDTDUMP_SRCS` / `FDTDUMP_OBJS`
- `FDTGET_SRCS` / `FDTGET_OBJS`
- `FDTPUT_SRCS` / `FDTPUT_OBJS`
- `FDTOVERLAY_SRCS` / `FDTOVERLAY_OBJS`
- All listed utilities share `util.c` in addition to their tool-specific source file.

## Control Flow
- The fragment contains only variable definitions.
- The top-level makefile consumes these lists for link targets and dependency-file inclusion.

## Dependencies
- Shared `util.c` support.
- Utility-specific C files such as `fdtdump.c` and `fdtget.c`.

## Integration Points
- Included from `sources/dtc/Makefile`.
- Connects the utility sources in this work item to the legacy build and CI flows.

## Risks
- Manual manifests can drift if a utility gains extra compilation units.
- Shared `util.c` makes those tools sensitive to utility-layer API changes even when their own sources are stable.

## Test/Build Signals
- Make-based CI implicitly validates these manifests by compiling the utilities.
- The listed source subset includes `fdtdump.c` and `fdtget.c`, both built through this fragment.
