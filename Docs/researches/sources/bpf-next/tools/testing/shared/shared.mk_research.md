# Research: sources/bpf-next/tools/testing/shared/shared.mk

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/shared/shared.mk`
Purpose: build system for shared userspace tests that import kernel data-structure code. Important symbols/config: sanitizer-enabled `CFLAGS/LDFLAGS`, include paths into kernel sources, `SHARED_OFILES`, generated headers (`map-shift.h`, `bit-length.h`, `autoconf.h`), optional `BUILD=32`, and `SHIFT`-parameterized xarray layout. Dependencies/integration: used by `tools/testing/vma/Makefile` and similar suites; builds rewritten `radix-tree.c`/`idr.c` via `sed` to expose static functions. Risks/study notes: this makefile is part of the harness semantics; sanitizers, generated config, and static-stripping can materially change behavior versus in-kernel builds.
