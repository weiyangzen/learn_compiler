# Research: sources/bpf-next/tools/include/linux/static_call_types.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/linux/static_call_types.h`
Purpose: shared type/macro definitions for static call metadata and trampoline naming.

Important symbols/configuration: symbol-prefix macros (`STATIC_CALL_KEY*`, `STATIC_CALL_TRAMP*`), `struct static_call_site`, `struct static_call_key`, `DECLARE_STATIC_CALL`, `static_call()`, `static_call_mod()`. Layout changes under `CONFIG_HAVE_STATIC_CALL` and `CONFIG_HAVE_STATIC_CALL_INLINE`.

Dependencies/integration: depends on `linux/types.h`, `stringify.h`, `compiler.h`; designed to cooperate with external tooling like objtool/compiler plugins that emit `.static_call_sites`.

Risks/study notes: low-bit flags in `static_call_site::key` are ABI/signature-sensitive. Behavior differs sharply between configs and module vs built-in builds; consumers must not assume one `struct static_call_key` layout.
