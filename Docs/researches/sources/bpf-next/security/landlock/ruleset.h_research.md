# Research: sources/bpf-next/security/landlock/ruleset.h

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/ruleset.h`
Purpose: type declarations and inline helpers for rules, rulesets, access-mask manipulation, and lookups. Important symbols: `struct landlock_layer`, `union landlock_key`, `enum landlock_key_type`, `struct landlock_id`, `struct landlock_rule`, `struct landlock_ruleset`, and helpers like `landlock_union_access_masks()`, `landlock_add_*_access_mask()`, `landlock_get_*_access_mask()`, `landlock_unmask_layers()`, and `landlock_init_layer_masks()`. Dependencies: `access.h`, `limits.h`, `object.h`. Integration role: public internal API used by syscalls and all enforcement code. Risks/study notes: `access_masks[]` stores per-layer handled subsets, not per-rule grants; that distinction drives future-proof ABI behavior and is easy to confuse.
