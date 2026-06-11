# Research: sources/bpf-next/drivers/mfd/db8500-prcmu.c

Source group: `group-002289-b70520f02cff`
Grouped report: `Docs/researches/groups/group-002289-b70520f02cff_research.md`

## `sources/bpf-next/drivers/mfd/db8500-prcmu.c`
- Purpose: central PRCMU driver for DB8500/Ux500 SoCs, covering mailbox protocol with firmware, clocks/PLLs, wakeups/IRQs, power domains, ABB I2C proxying, watchdog/temp-sense control, and MFD child creation.
- Important symbols/config: per-mailbox state machines `mb0_transfer`..`mb5_transfer`; global MMIO bases `prcmu_base`/`tcdm_base`; exported APIs like `db8500_prcmu_request_clock()`, `prcmu_clock_rate()`, `db8500_prcmu_set_arm_opp()`, `prcmu_abb_read/write()`, `prcmu_ac_wake_req()`, and reset/watchdog helpers.
- Dependencies/integration: depends on DT memory regions `"prcmu"` and `"prcmu-tcdm"`, threaded parent IRQ, custom IRQ domain for PRCMU wakeups, regulator child devices, AB8500 child discovery, and a firmware mailbox ABI encoded in TCDM offsets.
- Risks: many operations busy-wait on mailbox bits or hardware semaphores, sometimes without timeout; state is mostly global/static and assumes a single PRCMU instance; early-init temporary remap plus later probe remap increases ordering complexity; mailbox protocol correctness is spread across many magic offsets and hand-coded ACK parsers.
- Study notes: this is both an MFD core and a SoC services library; the most important conceptual split is mailbox-driven firmware RPCs versus direct PRCM MMIO clock/PLL programming.
