# Research: sources/bpf-next/tools/testing/shared/shared.h

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/shared/shared.h`
Purpose: base shared-test header establishing kernel-like macros in userspace. Important symbols/config: includes Linux type/bug/kernel/bitops/GFP/RCU headers; stubs `module_init/exit`, `MODULE_*`, and makes `dump_stack()` assert. Dependencies/integration: foundational include for most shared test code. Risks/study notes: `dump_stack()` becoming `assert(0)` means any unexpected call is a hard test abort.
