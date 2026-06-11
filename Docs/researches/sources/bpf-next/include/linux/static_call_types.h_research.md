# Research: sources/bpf-next/include/linux/static_call_types.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/static_call_types.h`
- Purpose / key symbols / deps: low-level type and macro layer for static calls. Defines symbol naming conventions for keys/trampolines, site-flag bits, `struct static_call_site`, `DECLARE_STATIC_CALL`, and the exact shape of `struct static_call_key` depending on inline/non-inline support. Also defines `static_call(name)` expansion.
- Integration / risks / study notes: this header matters for binary tooling because it names linker-visible symbols and the `.static_call_sites` schema. Risks include module/vmlinux differences (`static_call_mod`), low-bit flag encoding in site keys, and addressability tricks needed so tooling can retain symbols.
