# Research: sources/bcc/libbpf-tools/Makefile

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/libbpf-tools/Makefile`
Purpose: primary build/install Makefile for the libbpf-tools suite, covering skeleton generation, libbpf bootstrap, optional blazesym integration, app aliases, and installation. It is the central build orchestration for many standalone C/libbpf tools.

Important symbols/configuration: defines output directories, toolchain vars (`CLANG`, `LLVM_STRIP`, `BPFTOOL`, `LIBBPF_SRC`), app lists (`APPS`, `BZ_APPS`, aliases), common objects, and architecture normalization logic for `ARCH`. Pattern rules compile `.bpf.c` to BPF objects, generate `.skel.h` via bpftool, compile user-space `.c`, build bundled `libbpf.a`, and optionally vendor `libblazesym_c.a`.

Dependencies/integration/risk/study notes: this file integrates multiple subsystems: vendored `bpftool`, bundled libbpf, optional Rust/cargo-based blazesym, and optional `btfhub-archive` cloning for minimal CORE BTFs. It is strict (`-Werror`, `-Werror=undef`) and architecture-gated, so build portability issues will surface early.
