# Research: sources/bpf-next/tools/bpf/bpftool/Makefile

Source group: `group-004415-670c3ad71113`
Grouped report: `Docs/researches/groups/group-004415-670c3ad71113_research.md`

## `sources/bpf-next/tools/bpf/bpftool/Makefile`
- Purpose: complex build/orchestration script for `bpftool`, including libbpf bootstrap builds, optional LLVM/libbfd/crypto support, and CO-RE skeleton generation.
- Important configuration: builds two libbpf variants (`LIBBPF` and host-side `LIBBPF_BOOTSTRAP`); feature tests gate LLVM JIT disassembly, libbfd fallback, libcap support, libelf-zstd, and disassembler ABI differences; `SKIP_LLVM`, `SKIP_LIBBFD`, and `SKIP_CRYPTO` intentionally prune optional features.
- Build graph: bootstrap `bpftool` generates `vmlinux.h` and `.skel.h` from BTF when available; main binary links `disasm.o` from `kernel/bpf/disasm.c`; includes non-exported libbpf internal headers required by bpftool.
- Integration role: central packaging/build entrypoint for the broader bpftool CLI and its self-hosted code generation steps.
- Risks/study notes: feature-dependent `SRCS` pruning means behavior can vary significantly across build environments; multiple host/target toolchains are involved, so bootstrap vs final build mismatches are a common study area.
