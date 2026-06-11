# Research: sources/bpf-next/drivers/bus/stm32_rifsc.c

Source group: `group-001079-cd48924e997c`
Grouped report: `Docs/researches/groups/group-001079-cd48924e997c_research.md`

## `sources/bpf-next/drivers/bus/stm32_rifsc.c`
- Purpose: STM32 RIFSC firewall controller with optional debugfs dumps. It checks security/CID/semaphore state for peripherals, acquires/release semaphores when needed, registers as a firewall controller, filters child nodes, and exposes configuration state in debugfs.
- Important symbols: `stm32_rifsc_grant_access()`, semaphore helpers, `RIFSC_RISC_*` register set, hardware count extraction from `RIFSC_RISC_HWCFGR2`, and `stm32_rifsc_register_debugfs()`.
- Dependencies/integration: uses STM32 firewall core, DT compatibles for MP21/MP25, one MMIO resource, optional debugfs, and static name tables for RISUP/RIMU resources.
- Risks/study notes: visible MP21 workaround forcibly zeroes `nb_risal`; probe has no unregister rollback on later failures; debugfs RIMU dump loops while `rifsc->nb_rimu` is merely nonzero rather than bounded by the actual count, so partial-hardware variants could overreport.
