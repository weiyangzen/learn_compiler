# Research: sources/bpf-next/arch/s390/kernel/nospec-sysfs.c

Source group: `group-000868-343971c70d63`
Grouped report: `Docs/researches/groups/group-000868-343971c70d63_research.md`

## `sources/bpf-next/arch/s390/kernel/nospec-sysfs.c`
Purpose: exposes s390 Spectre mitigation status strings for CPU vulnerability sysfs reporting.

Important symbols/configuration: `cpu_show_spectre_v1()` always reports `__user pointer sanitization`; `cpu_show_spectre_v2()` reports `etokens`, `execute trampolines`, `limited branch prediction`, or `Vulnerable`.

Dependencies: facility test `156`, `nospec_uses_trampoline()`, `nobp_enabled()`.

Integration role: user-visible status endpoint corresponding to mitigation choices made in `nospec-branch.c`.

Risks: purely informational; output accuracy depends on the shared mitigation state staying coherent.

Study notes: read together with `nospec-branch.c`; this file does no policy itself.
