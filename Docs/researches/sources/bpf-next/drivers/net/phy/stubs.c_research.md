# Research: sources/bpf-next/drivers/net/phy/stubs.c

Source group: `group-002702-ad9400fa6121`
Grouped report: `Docs/researches/groups/group-002702-ad9400fa6121_research.md`

## `sources/bpf-next/drivers/net/phy/stubs.c`
Purpose: built-in stub anchor for `CONFIG_PHYLIB=m`, letting built-in code indirect through a module-provided `struct phylib_stubs`.
Important symbols/config: single exported global `const struct phylib_stubs *phylib_stubs`.
Dependencies/integration: relies on `linux/phylib_stubs.h`; no logic beyond symbol export.
Risks/study notes: effectively ABI glue; correctness depends on external initialization of the pointer.
