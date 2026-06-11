# Research: sources/bpf-next/tools/power/x86/turbostat/Makefile

Source group: `group-004567-c7b832fd48cb`
Grouped report: `Docs/researches/groups/group-004567-c7b832fd48cb_research.md`

## `sources/bpf-next/tools/power/x86/turbostat/Makefile`
- Purpose: minimal standalone build/install/snapshot Makefile for `turbostat`.
- Important symbols/config: `CC=$(CROSS_COMPILE)gcc`, overriden `CFLAGS` with `-O2 -Wall -Wextra`, kernel include path `-I../../../include`, header indirections via `-DMSRHEADER=...`, `-DINTEL_FAMILY_HEADER=...`, `-DBUILD_BUG_HEADER=...`, and link flags `-lcap -lrt`. `BUILD_OUTPUT` respects `O=...`.
- Dependencies: compiles only `turbostat.c`; install copies the binary and man page. `snapshot` vendors required kernel headers/macros into a dated tarball for external distribution.
- Integration role: this is a traditional kernel-tools subtree build file, separate from the ISST code but adjacent in `tools/power/x86`.
- Risks: no dependency tracking beyond the single `%.c` pattern rule. Snapshot output is date-based and non-reproducible. The vendored `bits.h` / `build_bug.h` in `snapshot` are hand-generated compatibility shims, so divergence from upstream kernel macros is possible.
- Study notes: `snapshot` is the most interesting target; it shows exactly which external kernel headers `turbostat.c` requires and how the tool is made portable outside a full kernel source tree.
