# Research: sources/bpf-next/drivers/ptp/ptp_dte.c

Source group: `group-003113-d4e34b6b902b`
Grouped report: `Docs/researches/groups/group-003113-d4e34b6b902b_research.md`

## `sources/bpf-next/drivers/ptp/ptp_dte.c`
Purpose: Broadcom DTE PTP timer driver for a simple NCO-backed PHC.

Important symbols/configuration: raw NCO register macros, wrap/overflow constants, `struct ptp_dte` state with software wrap tracking, and `ptp_dte_caps`.

Dependencies: platform device/MMIO APIs plus the common PTP clock core.

Integration role: maps PTP time/frequency adjustments onto a hardware NCO register set and registers a single PHC instance.

Risks: time representation is split across truncated register fields with software compensation for ignored low bits and multi-wrap tracking; suspend/resume manually saves/restores registers and special-cases `DTE_NCO_OVERFLOW_REG` formatting, so power-management bugs would directly corrupt time continuity.

Study notes: `dte_read_nco_with_ovf()` and `dte_write_nco_delta()` are the interesting logic; the rest is straightforward PTP wrapper code.
