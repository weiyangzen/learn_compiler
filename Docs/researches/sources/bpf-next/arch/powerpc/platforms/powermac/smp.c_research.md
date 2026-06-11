# Research: sources/bpf-next/arch/powerpc/platforms/powermac/smp.c

Source group: `group-000846-0371127538d5`
Grouped report: `Docs/researches/groups/group-000846-0371127538d5_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powermac/smp.c`
- Purpose: PowerMac SMP backend selecting either legacy `powersurge` support (`CONFIG_PPC_PMAC32_PSURGE`) or Core99/G4/G5 support, then wiring `smp_ops` in `pmac_setup_smp()`.
- Important symbols/config: `psurge_smp_ops`, `core99_smp_ops`, shared TB sync globals `pmac_tb_freeze`, `timebase`, `tb_req`; legacy paths use hardcoded MMIO addresses and a custom IRQ domain (`psurge_host`), while Core99 uses MPIC IPIs plus several timebase-freeze mechanisms (`i2c`, platform function, GPIO).
- Dependencies/integration: heavy ties to OF device-tree discovery (`of_find_node_*`, `of_machine_is_compatible`), PMAC feature calls, MPIC, PMAC I2C/platform functions, and low-level CPU start entry `__secondary_start_pmac_0`; hotplug hooks are installed when `CONFIG_HOTPLUG_CPU`.
- Risks/study notes: many boot-time races are handled by spinless shared globals and busy-waits (`tb_req`, `timebase`, `cpu_callin_map`), legacy code depends on fragile hardware quirks and undocumented registers, and reset/vector patching in `smp_core99_kick_cpu()` is architecture-critical. Study the timebase handoff paths first; they are the core correctness mechanism across both platform families.
