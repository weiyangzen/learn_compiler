# Research: sources/bpf-next/arch/mips/include/asm/sn/sn0/hubpi.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sn/sn0/hubpi.h`
- Purpose: SN0 processor-interface register map for protection, interrupt delivery, timers, graphics, and error spool/status handling.
- Important symbols: `PI_INT_*`, `PI_CC_*`, real-time/profile counter registers, extensive `PI_ERR_*` field definitions, error unions `pi_err_stack_t/pi_err_stat0_t/pi_err_stat1_t`, and interrupt-pending constants like `HUB_IP_RT`.
- Integration: fundamental header for local CPU interrupt control, cross-calls, error reporting, and timer facilities on the hub.
- Risks/study notes: error-status layout is nontrivial and split across multiple words; callers must interpret `WRBRRB` and error type together. This header is dense but clearly maps the hardware’s interrupt/error model.
