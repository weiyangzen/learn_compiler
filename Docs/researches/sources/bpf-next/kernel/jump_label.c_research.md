# Research: sources/bpf-next/kernel/jump_label.c

Source group: `group-003917-7801e779d009`
Grouped report: `Docs/researches/groups/group-003917-7801e779d009_research.md`

## `sources/bpf-next/kernel/jump_label.c`
- Purpose: core static key / jump label runtime. It initializes the built-in `__jump_table`, patches branch sites at boot and during key transitions, and handles module-owned jump entries.
- Important symbols/configuration: `jump_label_mutex`; sort helpers `jump_label_cmp()`/`jump_label_swap()`/`jump_label_sort_entries()`; refcount/state APIs `static_key_count()`, `static_key_fast_inc_not_disabled()`, `static_key_slow_inc*()`, `static_key_enable*()`, `static_key_disable*()`, `static_key_slow_dec*()`; patching path `jump_label_update()`/`__jump_label_update()`; boot setup `jump_label_init()` and RO sealing in `jump_label_init_ro()`. `CONFIG_MODULES`, `HAVE_JUMP_LABEL_BATCH`, `CONFIG_HAVE_ARCH_JUMP_LABEL_RELATIVE`, and `CONFIG_STATIC_KEYS_SELFTEST` materially change behavior.
- Dependencies: jump-entry accessors/macros from `static_key`/jump-label headers, architecture hooks `arch_jump_label_transform*()`, CPU hotplug read lock, module notifier APIs, RCU, kernel text classification helpers (`kernel_text_address`, `init_section_contains`, `within_module*`).
- Integration role: this is the central implementation behind `static_branch_*` and `static_key_*` APIs used across the kernel for near-zero-cost feature toggles after text patching.
- Risks: concurrency is subtle. `key->enabled == -1` is a transient “enable in progress” sentinel; correctness depends on lock ordering plus release stores after text patching. Module-linked keys overload low pointer bits in `key->type`; misuse or corruption breaks either entry-table or module-list interpretation. Patching must avoid init/exit text and reserved text ranges.
- Study notes: read alongside `linux/jump_label.h` and arch-specific `arch_jump_label_transform*()` implementations. The selftest at the bottom only covers basic enable/disable semantics, not module or batching edge cases.
