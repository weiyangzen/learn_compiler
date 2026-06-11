# Research: sources/bpf-next/tools/testing/selftests/bpf/libarena/Makefile

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/libarena/Makefile`
- Purpose: standalone build logic for libarena BPF objects, combined linked objects, and generated skeleton headers, including an ASAN-instrumented variant.
- Important symbols: defaults `CLANG`, `BPFTOOL`, `LDLIBS`, endianness detection for `--target=bpfel/bpfeb`, wildcard discovery of `src/*.bpf.c` and `selftests/*.bpf.c`, `ASAN_FLAGS`, `BPF_CFLAGS`, `libarena*.skel.h` and `libarena*.bpf.o` rules.
- Dependencies/integration: expects libbpf headers/tools, the parent BPF selftests tree, and a usable `bpftool`.
- Risks/study notes: source discovery is wildcard-based, so adding/removing files changes the build product set automatically. The standalone defaults are convenient but make environment assumptions explicit.
