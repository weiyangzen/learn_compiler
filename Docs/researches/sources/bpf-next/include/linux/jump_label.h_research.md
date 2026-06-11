# Research: sources/bpf-next/include/linux/jump_label.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/jump_label.h`
- Purpose: defines the static key / jump label API for patchable fast-path branches, including both true jump-label backends and non-patching fallbacks.
- Important symbols/config:
  - Core types: `struct static_key`, `struct static_key_true`, `struct static_key_false`, `struct jump_entry`.
  - Definition macros: `DEFINE_STATIC_KEY_TRUE/FALSE`, array and RO variants, `DEFINE_STATIC_KEY_MAYBE`.
  - Query/control: `static_branch_likely/unlikely`, `static_branch_enable/disable`, `static_branch_inc/dec`, `static_key_*`.
  - `CONFIG_JUMP_LABEL` and `CONFIG_HAVE_ARCH_JUMP_LABEL_RELATIVE` switch layout and behavior.
- Dependencies: atomics, compiler helpers, cleanup guards, architecture jump-label hooks from `<asm/jump_label.h>`.
- Integration role: used throughout the kernel to make rarely-enabled features nearly free on the fast path, including security/debug/trace feature toggles.
- Risks:
  - API deliberately deprecates direct `struct static_key` use in favor of typed wrappers; mixing them defeats type-checked branch macros.
  - runtime enabling/disabling is a very slow path because it patches code globally.
- Study notes: the branch polarity logic depends on both initial key type and likely/unlikely site type; the long comment is the real semantic map.
