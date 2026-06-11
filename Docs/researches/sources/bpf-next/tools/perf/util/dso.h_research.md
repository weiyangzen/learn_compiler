# Research: sources/bpf-next/tools/perf/util/dso.h

Source group: `group-004550-754b3e0f2853`
Grouped report: `Docs/researches/groups/group-004550-754b3e0f2853_research.md`

## `sources/bpf-next/tools/perf/util/dso.h`
- Purpose: master DSO contract, defining object identity, source/binary classifications, cached-data machinery, and the refcounted `struct dso`.
- Key pieces: large enums (`dso_binary_type`, `dso_space_type`, `dso_swap_type`, `dso_load_errno`), `struct dso_id`, `struct dso_data`, `struct dso_cache`, and many inline accessors around the RC-checked `struct dso`.
- Dependencies/integration: shared across most perf subsystems; exposes file-data APIs, module parsing, build-id operations, and symbol-source metadata.
- Risks/study notes: very wide public surface means callers are tightly coupled to DSO internals; comments are important here, especially for the fd-cache contract and the difference between reading from file offsets vs. mapped addresses.
