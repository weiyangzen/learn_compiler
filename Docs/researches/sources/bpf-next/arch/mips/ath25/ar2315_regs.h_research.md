# Research: sources/bpf-next/arch/mips/ath25/ar2315_regs.h

Source group: `group-000767-59a67cc5fc3a`
Grouped report: `Docs/researches/groups/group-000767-59a67cc5fc3a_research.md`

## `sources/bpf-next/arch/mips/ath25/ar2315_regs.h`
Purpose: register/bitfield/IRQ/address definitions for AR2315+ SoCs.

Important symbols/configuration: defines CPU IRQ mapping, misc IRQ numbering, MMIO base addresses, reset/clock/PCI/AHB/watchdog/timer/local-bus register offsets, and field masks/shifts used by `ar2315.c`.

Dependencies: consumed directly by backend code; no executable logic here.

Integration role: ABI-style hardware contract for the AR2315 backend.

Risks: macro typo-like issue: `AR2315_RESET_SYSTEM` is built from bare `RESET_COLD_*` names rather than `AR2315_RESET_COLD_*`, which looks suspicious in isolation and merits checking against surrounding headers/preprocessor context.

Study notes: this header is essential for auditing clock and PCI setup math in `ar2315.c`.
