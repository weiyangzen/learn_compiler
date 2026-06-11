# Research: sources/bpf-next/drivers/scsi/qlogicfas408.h

Source group: `group-003272-024deba5fe21`
Grouped report: `Docs/researches/groups/group-003272-024deba5fe21_research.md`

## `sources/bpf-next/drivers/scsi/qlogicfas408.h`
Purpose: shared configuration header and ABI surface for FAS408-based drivers.

Important symbols/configuration: compile-time tuning knobs include `QL_TURBO_PDMA`, `QL_ENABLE_PARITY`, `QL_RESET_AT_START`, `XTALFREQ`, `SLOWCABLE`, `FASTSCSI`, `FASTCLK`, `SYNCXFRPD`, and `SYNCOFFST`; `struct qlogicfas408_priv` is the per-host private state; `REG0`/`REG1` are register-bank switching macros; `WATCHDOG` defines a 5,000,000-jiffy timeout unit comment says “microseconds” but code uses `jiffies`.

Dependencies: used by both `qlogicfas.c` and `qlogicfas408.c`; assumes Linux SCSI host `hostdata` layout via `get_priv_by_cmd()` and `get_priv_by_host()` macros.

Integration role: provides the shared private structure, helper declarations, and hardware tuning constants that shape runtime behavior.

Risks: macro-heavy hardware access obscures control flow and depends on local variables named `qbase` and `int_type`; comment/unit mismatch on `WATCHDOG` can mislead maintenance; fixed-size `qinfo[80]` invites truncation risk if strings grow.

Study notes: this file is the quickest map of what state the low-level driver carries and which behavior is compile-time policy rather than runtime negotiation.
