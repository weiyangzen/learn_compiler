# Research: sources/bpf-next/security/apparmor/include/sig_names.h

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/include/sig_names.h`
Purpose: static mapping tables from Linux signal numbers to AppArmor’s mediated signal IDs and printable names.

Important symbols/configuration: `sig_map[]` handles aliases and arch-dependent signals; `sig_names[]` is indexed by the mapped internal value and includes a final `"exists"` sentinel.

Dependencies/integration: used by `ipc.c` audit formatting and signal-number normalization.

Risks: arch-conditional entries can change table population; callers must handle `SIGUNKNOWN` and realtime signals separately.

Study notes: AppArmor signal mediation uses its own compact namespace, not raw Linux signal numbers.
