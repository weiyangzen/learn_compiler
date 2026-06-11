# Research: sources/bpf-next/tools/verification/rvgen/rvgen/templates/Kconfig

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/tools/verification/rvgen/rvgen/templates/Kconfig`
Kconfig template for generated RV monitors. It injects monitor-specific dependency/select placeholders (`%%MONITOR_DEPS%%`, `%%MONITOR_CLASS_TYPE%%`) and defines the user-visible bool option. Study note: this is build-time plumbing, not runtime logic.
