# Research: sources/bpftool/src/Makefile

Source group: `group-004684-67b5473be43a`
Grouped report: `Docs/researches/groups/group-004684-67b5473be43a_research.md`

## `sources/bpftool/src/Makefile`
- Purpose: main build logic for bpftool, including libbpf vendoring/bootstrap build, feature detection, optional LLVM/libbfd/crypto support, skeleton generation, install, and docs.
- Important symbols/config: `BPF_DIR`, `LIBBPF_*`, `BOOTSTRAP_OUTPUT`, `LIBBPF_INTERNAL_HDRS`, `FEATURE_TESTS`, `SKIP_LLVM`, `SKIP_LIBBFD`, `SKIP_CRYPTO`, `VMLINUX_BTF_PATHS`, `BUILD_BPF_SKELS`, `BPFTOOL_BOOTSTRAP`, `SRCS`, `OBJS`.
- Dependencies: recursive libbpf build in `$(srctree)/libbpf/src`; feature probes via `Makefile.feature`; optional `llvm-config`, `clang`, `llvm-strip`, `libelf`, `zlib`, `zstd`, `libcap`, `libbfd`, `libcrypto`.
- Integration role: orchestrates two toolchains: host bpftool bootstrap binary for generating `vmlinux.h`/skeletons, and target bpftool binary for final build. Also imports kernel disassembler source as `disasm.o`.
- Risks: many build-time feature branches. Missing/incorrect `VMLINUX_BTF` disables skeleton generation and adds `-DBPFTOOL_WITHOUT_SKELETONS`; crypto/LLVM/libbfd toggles change source set and behavior. Bootstrap and target include paths must stay aligned with the libbpf header-copy rules.
- Study notes: the bootstrap path is central to understanding generated artifacts; `prog.o` depends on `profiler.skel.h`, `pids.o` on `pid_iter.skel.h`, so skeleton generation is a first-class build feature, not an optional post-step.
