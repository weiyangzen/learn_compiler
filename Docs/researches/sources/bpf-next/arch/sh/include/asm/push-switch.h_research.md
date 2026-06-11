# Research: sources/bpf-next/arch/sh/include/asm/push-switch.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/push-switch.h`
- Purpose/key symbols: Platform data/state for debounced push-switch drivers. `push_switch` holds current state, debounce timer, work item, and owning platform device; `push_switch_platform_info` supplies IRQ handler/flags and switch metadata.
- Dependencies/integration/risks: Integrates timers, workqueues, IRQ handlers, and platform devices. Risk is debounce/work sequencing living outside this header.
