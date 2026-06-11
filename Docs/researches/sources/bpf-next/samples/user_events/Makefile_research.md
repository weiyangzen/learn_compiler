# Research: sources/bpf-next/samples/user_events/Makefile

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/user_events/Makefile`
- Purpose / key symbols: standalone makefile for building `example` from `example.c`, adding `-Wl,-no-as-needed`, `-Wall`, and `../../usr/include`.
- Dependencies / integration / risks / study notes: unlike the Kbuild snippets above, this is a local makefile for a single tracing sample binary; the link flag matters because the tracing/userspace linkage can otherwise drop needed pieces.
