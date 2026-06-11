# Research: sources/bpf-next/tools/lib/symbol/Makefile

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/symbol/Makefile`
Purpose: builds and installs `libsymbol.a` and `kallsyms.h`. Important configuration: GNU11, `-U_FORTIFY_SOURCE` plus `-D_FORTIFY_SOURCE` in non-debug builds, `WERROR`, and shared tool include paths under `tools/lib` and `tools/include`. Dependencies/integration: uses common `tools/build` and `tools/scripts` make includes, producing an archive built from `libsymbol-in.o`. Risks/study notes: this is static-library-only packaging; header install surface is intentionally narrow.
