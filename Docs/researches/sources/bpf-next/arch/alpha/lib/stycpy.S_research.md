# Research: sources/bpf-next/arch/alpha/lib/stycpy.S

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/alpha/lib/stycpy.S`
Thin composition unit that assembles `strcpy`, `strcat`, and `stxcpy` implementations into one object, selecting `ev67-strcat.S` and `ev6-stxcpy.S` when configured. Dependencies are purely preprocessor/config driven (`CONFIG_ALPHA_EV67`, `CONFIG_ALPHA_EV6`). Study note: behavior lives in included assembly files, so this file’s role is build-time variant selection rather than standalone logic.
