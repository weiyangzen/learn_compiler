# Research: sources/bpf-next/tools/testing/selftests/rseq/compiler.h

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/compiler.h`
Purpose: internal helper header for rseq code generation and compiler workarounds, especially around `asm goto`.

Important symbols/configuration: `rseq_after_asm_goto()` emits a volatile asm memory clobber to work around known GCC/Clang miscompilations. It also defines token concatenation helpers and `rseq_unqual_scalar_typeof()` using C11 `_Generic` or C++ type traits.

Dependencies/integration: intended for inclusion by the rseq implementation headers/source, not as a standalone test asset.

Risks: compiler-version workarounds are intentionally broad and conservative; performance-sensitive code pays a small cost to avoid historic miscompilers.

Study notes: this header is part of the “binary-tooling-relevant” layer because it shapes how critical inline asm is compiled.
