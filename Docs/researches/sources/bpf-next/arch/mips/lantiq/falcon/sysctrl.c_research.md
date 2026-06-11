# Research: sources/bpf-next/arch/mips/lantiq/falcon/sysctrl.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lantiq/falcon/sysctrl.c`
Purpose: Falcon system-control, clock-gate, and MMIO-core initialization.

Important symbols/configuration: sysctl/status register offsets and activation bits; `sysctl_activate/deactivate/clken/clkdis/reboot`; `falcon_gpe_enable()` programs GPE frequency from fuse/config state; `clkdev_add_sys()` allocates synthetic clocks with sysctl-backed callbacks; `ltq_soc_init()` maps DT-described core ranges, enables GPE, sets static CPU/FPI/IO rates, and registers many device clocks.

Dependencies/integration: depends on DT nodes (`lantiq,status-falcon`, `sys1-falcon`, etc.), common `clk.h`, and platform MMIO globals (`ltq_sys1_membase`, `ltq_ebu_membase`). It is the Falcon implementation behind common `ltq_soc_init()`.

Risks: panics if mandatory DT nodes/resources/remaps are missing; uses polling loops with large fixed retry counts; clock-device objects are heap-allocated and never freed.

Study notes: most device enablement is encoded as clock registration rather than direct driver-side PM hooks.
