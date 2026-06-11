# Research: sources/bpf-next/drivers/watchdog/octeon-wdt-nmi.S

Source group: `group-003515-450f3ebdba82`
Grouped report: `Docs/researches/groups/group-003515-450f3ebdba82_research.md`

## `sources/bpf-next/drivers/watchdog/octeon-wdt-nmi.S`
MIPS assembly stage-2 NMI handler that reconfigures CVMSEG, saves all GPRs into CVMSEG, zeroes the scratch area for erratum handling, sets up a stack, and tail-calls `octeon_wdt_nmi_stage3()` in C. Its integration role is to preserve machine state in a watchdog-triggered NMI path where normal kernel stack/state cannot be trusted. Study note: the infinite loop after returning is intentional; if stage 3 returns, recovery is no longer attempted.
