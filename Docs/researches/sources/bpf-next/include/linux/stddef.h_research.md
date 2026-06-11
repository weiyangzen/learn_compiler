# Research: sources/bpf-next/include/linux/stddef.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/stddef.h`
- Purpose / key symbols / deps: kernel-local foundational C helpers. Defines `NULL`, boolean enum constants, `offsetof`, `sizeof_field`, `offsetofend`, `struct_group*` helpers, flexible-array declaration helper, and trailing-overlap macros. Includes UAPI stddef base.
- Integration / risks / study notes: this header is heavily used for layout-safe metaprogramming. Risks are mostly around structure-layout tricks: `struct_group` and overlap helpers are meant to preserve exact layout, so misuse can create subtle aliasing/layout assumptions.
