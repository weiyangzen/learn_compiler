# Research: sources/bpf-next/arch/x86/boot/main.c

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/main.c`
Top-level real-mode setup entry: it initializes default I/O ops, copies header data into `boot_params`, starts the early console, sets up heap bounds, validates the CPU, probes memory/APM/EDD/video, and finally transitions to protected mode. It is the orchestration hub for the 16-bit boot path, and the key study note is the strict sequencing of console/heap/CPU/memory/video before `go_to_protected_mode()`.
