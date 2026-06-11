# Research: sources/bpf-next/tools/testing/selftests/powerpc/copyloops/linux/export.h

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/linux/export.h`
Purpose: stub out kernel export macros so copied kernel assembly links in userspace. It defines `EXPORT_SYMBOL`, `EXPORT_SYMBOL_GPL`, and `EXPORT_SYMBOL_KASAN` as no-ops. Integration is purely build-enabling.
