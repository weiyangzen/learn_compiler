# Research: sources/bpf-next/net/llc/Makefile

Source group: `group-004086-be5db6f48ee8`
Grouped report: `Docs/researches/groups/group-004086-be5db6f48ee8_research.md`

## `sources/bpf-next/net/llc/Makefile`
Builds the base `llc.o` core from `llc_core/input/output`, and `llc2.o` from the connection/socket/state-machine files, with optional `llc_proc.o` and `sysctl_net_llc.o` behind `CONFIG_PROC_FS` and `CONFIG_SYSCTL`. This file is the build map showing the split between basic LLC framing and LLC2 connection-oriented support.
