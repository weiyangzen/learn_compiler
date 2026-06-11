# Research: sources/binutils-gdb/ld/emulparams/aixppc.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/aixppc.sh`
Purpose: Older/non-AIX5 PowerPC AIX/XCOFF settings. Key config: 32-bit format `aixcoff-rs6000`, 64-bit format `aixcoff64-rs6000`, `ARCH=powerpc`. Dependencies/integration: parallel to `aix5ppc.sh` with different 64-bit format name. Risks/study: subtle format-string changes likely map to different BFD backends/ABI revisions.
