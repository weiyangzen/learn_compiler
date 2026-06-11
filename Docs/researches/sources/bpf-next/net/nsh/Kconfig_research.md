# Research: sources/bpf-next/net/nsh/Kconfig

Source group: `group-004120-60c7cdacd92e`
Grouped report: `Docs/researches/groups/group-004120-60c7cdacd92e_research.md`

## `sources/bpf-next/net/nsh/Kconfig`
Purpose: build-time toggle for the Network Service Header subsystem. Important configuration: `NET_NSH` is a tristate, defaults off, and help text explicitly scopes support to NSH MD type 1 and current Open vSwitch use. Dependencies/integration: this option gates compilation of `nsh.o` and is selected by Open vSwitch in the provided OVS Kconfig. Risks/study notes: the help text narrows feature expectations; if behavior seems missing, first confirm `CONFIG_NET_NSH` and the MD type assumption.
