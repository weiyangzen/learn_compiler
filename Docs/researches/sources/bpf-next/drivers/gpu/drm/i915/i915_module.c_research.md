# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_module.c

Source group: `group-001690-b3676bad382f`
Grouped report: `Docs/researches/groups/group-001690-b3676bad382f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_module.c`
Purpose: module init/exit orchestration for i915 subsystem pieces and PCI registration. Key symbols: `i915_check_nomodeset()`, ordered `init_funcs[]`, `i915_init()`, `i915_exit()`, and `init_progress`. Dependencies/integration: sequences various submodule init/exit hooks, selftests, PCI driver registration, and perf sysctl registration, with rollback on failure. Risks/study notes: init ordering is part of the ABI of bring-up; positive-return “early success” is reserved for init functions without teardown, so adding new entries requires careful error semantics.
