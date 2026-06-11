# Research: sources/bpf-next/tools/mm/Makefile

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/mm/Makefile`
Build/install recipe for `tools/mm` utilities. It defines `BUILD_TARGETS=page-types slabinfo page_owner_sort thp_swap_allocator_test`, links them against `../lib/api/libapi.a`, uses simple `%: %.c` compilation, and installs binaries plus `thpmaps` into `$(sbindir)`. Integration role: local userspace tooling build entry for MM diagnostics. Risk: very simple dependency model; per-target custom flags or generated sources are not handled here.
