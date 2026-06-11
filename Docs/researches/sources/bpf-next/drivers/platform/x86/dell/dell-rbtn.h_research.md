# Research: sources/bpf-next/drivers/platform/x86/dell/dell-rbtn.h

Source group: `group-003082-64e21d017497`
Grouped report: `Docs/researches/groups/group-003082-64e21d017497_research.md`

## `sources/bpf-next/drivers/platform/x86/dell/dell-rbtn.h`
- Purpose: tiny header exposing Dell airplane-mode notifier registration to other Dell drivers.
- Important symbols: `dell_rbtn_notifier_register()` and `dell_rbtn_notifier_unregister()`.
- Integration role: allows `dell-laptop.c` to consume `dell-rbtn` slider events without linking against internal state.
- Risks: no stubs or guards here; callers use `symbol_request()` instead of direct linkage to avoid init-order/module issues.
- Study notes: this header exists purely for cross-driver coordination.
