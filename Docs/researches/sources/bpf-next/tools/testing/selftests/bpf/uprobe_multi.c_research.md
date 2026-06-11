# Research: sources/bpf-next/tools/testing/selftests/bpf/uprobe_multi.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/uprobe_multi.c`
- Purpose: stress/fixture binary for multi-uprobe and USDT selftests, generating very large numbers of weak probe targets and probe sites.
- Important symbols/config: macro families `F10`/`F100`/`F1000`/`F10000` expand into 50k weak functions `uprobe_multi_func_*`; `bench()` calls all of them; `PROBE*` macros emit 50k `STAP_PROBE(test, usdt)` sites in `usdt()`. `trigger_uprobe()` pages build-id memory in or out around `build_id_start`/`build_id_end` with `madvise`, `mincore`, `MADV_POPULATE_READ`, and `MADV_PAGEOUT`.
- Dependencies/integration: depends on SystemTap `sdt.h`, runtime VM syscalls, and external linker-provided build-id symbols. `main()` exposes modes `bench`, `usdt`, `uprobe-paged-out`, `uprobe-paged-in` for selftests to invoke.
- Risks: macro expansion intentionally creates a huge binary and compile load; `MADV_PAGEOUT` behavior is kernel-dependent and polled heuristically. Probe correctness depends on build-id residency and weak symbol resolution semantics.
- Study notes: this file is a synthetic workload generator rather than production logic; it targets attach-scaling and build-id/paged-out uprobe corner cases.
