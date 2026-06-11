# Research: sources/bpf-next/arch/sh/boards/mach-se/7721/setup.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-se/7721/setup.c`
Purpose: basic SE7721 device registration for heartbeat and CF IDE plus USB-related port setup. Important symbols: `se7721_devices_setup()` invokes `mrshpc_setup_windows()`, and `se7721_setup()` writes several port-control registers for USB and bus selection. Dependencies/integration: tied to `init_se7721_IRQ()`. Risks/study: direct port writes in `se7721_setup()` are opaque but necessary for peripheral visibility.
