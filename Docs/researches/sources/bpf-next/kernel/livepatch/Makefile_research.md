# Research: sources/bpf-next/kernel/livepatch/Makefile

Source group: `group-003918-0971a66dd1ff`
Grouped report: `Docs/researches/groups/group-003918-0971a66dd1ff_research.md`

## `sources/bpf-next/kernel/livepatch/Makefile`
Purpose: build rule for the livepatch subsystem.

Important symbols/configuration:
- `obj-$(CONFIG_LIVEPATCH) += livepatch.o`
- `livepatch-objs := core.o patch.o shadow.o state.o transition.o`

Dependencies:
- Entire subsystem is compiled only when `CONFIG_LIVEPATCH=y`.
- The linked composite object consists of core patch registration, shadow vars, state tracking, and transition logic, as implied by filenames.

Integration role:
- Aggregates livepatch implementation units into one built object.

Risks:
- File list defines the subsystem composition boundary; missing/extra object changes ABI/runtime behavior.
- No config split per subcomponent here: all listed objects are coupled under `CONFIG_LIVEPATCH`.

Study notes:
- Use alongside `Kconfig` to understand the livepatch build graph: enablement is centralized and all runtime pieces are bundled together.
