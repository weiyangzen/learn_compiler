# Research: sources/bpf-next/arch/x86/platform/olpc/olpc.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/olpc/olpc.c`
Core OLPC platform detection and EC registration layer: verifies OFW presence, reads board revision from DT, installs XO-1 or XO-1.5 EC driver callbacks, registers platform devices, and optionally overrides PCI init on older XO-1 systems. Important symbols are `olpc_platform_info`, `olpc_xo1_ec_cmd()`, `platform_detect()`, and the two `olpc_ec_driver` instances. Risks are direct EC port protocol timing/retry behavior and early-board-revision branching that controls many later platform paths.
