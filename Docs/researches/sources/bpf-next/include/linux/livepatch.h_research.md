# Research: sources/bpf-next/include/linux/livepatch.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/livepatch.h`
- Purpose: central public API and core data structures for kernel live patching.
- Important symbols: transition state macros; `struct klp_func`, `klp_object`, `klp_state`, `klp_patch`; iteration helpers `klp_for_each_*`; APIs for enabling patches, module notifications, shadow variables, state lookup, and relocation application.
- Dependencies/integration: tightly integrated with modules, ftrace, completions, lists, scheduler/livepatch coordination, and optional build-time `CONFIG_LIVEPATCH` stubs.
- Risks/study notes: patch state is explicitly modeled by `patched`/`transition`; external users must respect lifecycle sequencing, especially around dynamic nop objects, shadow allocations, and module coming/going hooks.
