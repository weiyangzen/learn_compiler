# Research: sources/bpf-next/arch/arm/common/bL_switcher_dummy_if.c

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/common/bL_switcher_dummy_if.c`
Purpose: Debug-only miscdevice user interface for requesting big.LITTLE switches from userspace.

Important symbols/configuration: `bL_switcher_write()` accepts exactly a `"<cpu>,<cluster>"` 3-byte command and calls `bL_switch_request()`. Exposed as miscdevice `"b.L_switcher"`.

Dependencies/integration: Thin wrapper over `asm/bL_switcher.h`; module registration uses `module_misc_device`.

Risks/study notes: Parsing is intentionally primitive: only single-digit CPU IDs and cluster `0`/`1` are accepted. Suitable only for debugging, not robust control.
