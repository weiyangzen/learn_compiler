# Research: sources/bpf-next/tools/tracing/rtla/Makefile

Source group: `group-004678-c8cc3038d406`
Grouped report: `Docs/researches/groups/group-004678-c8cc3038d406_research.md`

## `sources/bpf-next/tools/tracing/rtla/Makefile`
- Purpose: builds the `rtla` tool, optional static binary, unit tests, examples, docs, and optional BPF skeleton artifacts.
- Important symbols/config: feature tests for `libtraceevent`, `libtracefs`, `libcpupower`, `libcheck`, `libbpf`, `clang-bpf-co-re`, `bpftool-skeletons`; conditional `BUILD_BPF_SKEL` rules for `timerlat.skel.h` and example/test BPF objects.
- Dependencies/integration: includes `Makefile.rtla` and `tests/unit/Makefile.unit`; `check` target runs Perl `prove` with `RTLA` and `BPFTOOL`.
- Risks/study notes: BPF support is optional and build-time detected; when disabled, stub artifacts/messages are generated instead of real skeletons or objects.
