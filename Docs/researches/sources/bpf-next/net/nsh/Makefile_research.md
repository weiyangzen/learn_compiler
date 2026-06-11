# Research: sources/bpf-next/net/nsh/Makefile

Source group: `group-004120-60c7cdacd92e`
Grouped report: `Docs/researches/groups/group-004120-60c7cdacd92e_research.md`

## `sources/bpf-next/net/nsh/Makefile`
Purpose: minimal build wiring for the NSH module. Important configuration: `obj-$(CONFIG_NET_NSH) += nsh.o`. Dependencies/integration: directly tied to `NET_NSH`; no subobject split, so all NSH functionality in this subset lives in `nsh.c`. Risks/study notes: none beyond confirming the config symbol when tracing whether exported `nsh_push()/nsh_pop()` are available.
