# Research: sources/bpf-next/arch/arm/mach-highbank/highbank.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-highbank/highbank.c`
- Purpose: DT machine setup for Highbank/ECX-2000, including SCU mapping, secure L2 writes, IRQ init, platform poweroff, coherent-DMA notifiers, key notifications, and cpuidle device registration.
- Important symbols: `sregs_base`, `scu_base_addr`, `highbank_l2c310_write_sec()`, `highbank_platform_notifier()`, `highbank_init()`, `highbank_cpuidle_device`.
- Dependencies/integration/risk: depends on DT nodes (`hb-sregs`, `arm,cortex-a9`), PSCI suspend presence, PL320 IPC, and sysregs helpers; DMA coherence is enabled per-device by poking system registers based on compatible strings and MMIO base addresses.
