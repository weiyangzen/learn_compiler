# Research: sources/bpf-next/tools/testing/shared/xarray-shared.c

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/shared/xarray-shared.c`
Purpose: userspace shim compiling kernel `lib/xarray.c` under the shared harness. Important symbols: inclusion of `xarray-shared.h` then `../../../lib/xarray.c`. Dependencies/integration: build behavior controlled by `generated/map-shift.h` and config shims. Risks/study notes: no local logic.
