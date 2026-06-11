# Research: sources/bpf-next/tools/net/ynl/Makefile

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/net/ynl/Makefile`
Top-level build/install orchestrator for YNL C/Python tooling. It recurses into `lib`, `generated`, `ynltool`, and `tests`, archives `libynl.a` from `lib/ynl.o` plus generated `*-user.o`, installs headers/library/tool/Python package, and exposes `lint`, `schema_check`, and `run_tests` convenience targets. Integration role: umbrella build for YAML netlink spec consumers. Risk: build assumes `pip`, `yamllint`, and spec layout under `Documentation/netlink/specs`; `ar` composition depends on generated objects existing.
