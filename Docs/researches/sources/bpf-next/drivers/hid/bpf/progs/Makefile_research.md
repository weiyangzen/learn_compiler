# Research: sources/bpf-next/drivers/hid/bpf/progs/Makefile

Source group: `group-001853-af0bf2998dd6`
Grouped report: `Docs/researches/groups/group-001853-af0bf2998dd6_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/Makefile`
- Purpose: build system for all `.bpf.c` programs in this directory, including generation of `vmlinux.h`, local libbpf bootstrap artifacts, and `bpftool`.
- Important symbols/config: `OUTPUT`, `TOOLS_PATH`, `BPFTOOL_SRC`, `LIBBPF_SRC`, `VMLINUX_BTF_PATHS`, `INCLUDES`, `CFLAGS`, `SOURCES`, `TARGETS`, and the `VMLINUX_H` override.
- Dependencies: requires `clang`, `llvm-strip`, kernel `tools/` subtrees for `libbpf` and `bpftool`, and some usable BTF source from the probed `VMLINUX_BTF_PATHS`.
- Integration role: `%.bpf.o` compiles each BPF program with `--target=bpf -O2 -Wall -Werror`, `vmlinux.h` is generated from BTF via `bpftool btf dump`, and local bootstrap builds of libbpf/bpftool are used unless overridden.
- Risks: build success depends on finding a matching `vmlinux` BTF; compilation treats warnings as errors; `VMLINUX_BTF` picks the first existing path, which may not match the intended kernel tree if multiple candidates exist.
- Study notes: `FixedSizeVendorReport`-style descriptor synthesis in these sources depends on generated `vmlinux.h` and libbpf headers being available locally; `CROSS_COMPILE` changes how bootstrap `bpftool` is built.
