# Research: sources/bpf-next/tools/tracing/latency/Makefile

Source group: `group-004678-c8cc3038d406`
Grouped report: `Docs/researches/groups/group-004678-c8cc3038d406_research.md`

## `sources/bpf-next/tools/tracing/latency/Makefile`
- Purpose: builds and installs the `latency-collector` userspace binary.
- Important symbols/config: computes `srctree`/`OUTPUT`, exports toolchain vars, feature-tests `libtraceevent` and `libtracefs`, links `latency-collector` from `latency-collector-in.o`.
- Dependencies/integration: uses kernel `tools/build/Makefile.include`, `Makefile.feature`, and `Makefile.config`; supports `install` into `/usr/bin`.
- Risks/study notes: build is feature-gated at make time; the generated `Makefile.config` and shared kernel tooling are required for a successful non-clean target build.
