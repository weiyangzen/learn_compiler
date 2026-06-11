# Research: sources/bpf-next/include/kunit/of.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/kunit/of.h`
KUnit helpers for device-tree object lifetime and overlay application. It conditionally provides managed wrappers for `of_node_put()` and `of_overlay_fdt_apply()`, skip-on-missing-config stubs, plus macros for built-in overlay symbol naming (`OF_OVERLAY_DECLARE`, `of_overlay_apply_kunit`). Risks: behavior depends on several Kconfig combinations, and the overlay helper assumes dtbo objects compiled with specific linker symbols.
