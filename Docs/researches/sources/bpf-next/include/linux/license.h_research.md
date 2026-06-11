# Research: sources/bpf-next/include/linux/license.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/license.h`
Single helper `license_is_gpl_compatible()` checking a hard-coded whitelist of module license strings. It depends only on `strcmp`.

Integration role is policy gating for module licensing checks. Risk is intentionally narrow matching: alternate spellings are not accepted unless explicitly listed.
