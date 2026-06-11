# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-sriox-defs.h

Source group: `group-000781-c547399cc990`
Grouped report: `Docs/researches/groups/group-000781-c547399cc990_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-sriox-defs.h`
Purpose: extensive register map for the SRIO controller, covering access control, message ingress/egress, maintenance transactions, interrupts, bells, credits, tagging, and status. Important symbols: large `CVMX_SRIOX_*` macro set and unions for `imsg_*`, `omsg_*`, `maint_*`, `int_*`, `rx/tx_*`, with many model-specific layouts (`cn63xx`, `cn63xxp1`).

Dependencies/integration: pure CSR ABI layer for SRIO driver/runtime code. Risks/study notes: this file is dense and revision-sensitive; interrupt/status unions expose multiple protocol-level event classes, and model-specific field widths/removed bits make blind reuse across chips unsafe.
