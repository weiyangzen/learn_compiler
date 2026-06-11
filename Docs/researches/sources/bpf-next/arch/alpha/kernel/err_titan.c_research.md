# Research: sources/bpf-next/arch/alpha/kernel/err_titan.c

Source group: `group-000678-a82547cd5dbd`
Grouped report: `Docs/researches/groups/group-000678-a82547cd5dbd_research.md`

## `sources/bpf-next/arch/alpha/kernel/err_titan.c`
Purpose: Titan/Privateer system-error handling, parsing logout frames for CChip/PChip faults, emitting diagnostics, and registering Titan-specific annotated subpacket handlers.
Important symbols: `titan_machine_check`, `titan_process_logout_frame`, `titan_parse_c_misc`, `titan_parse_p_serror`, `titan_parse_p_perror`, `titan_parse_p_agperror`; `privateer_process_logout_frame` multiplexes EV6/Titan/environmental handling by PAL machine-check code.
Dependencies/integration: uses EV6 generic handlers (`ev6_machine_check`, `ev6_process_logout_frame`), dispatches converted interrupt sources with `titan_dispatch_irqs`, and registers annotation tables/subpacket handlers through CDL registration APIs.
Risks/study notes: the code explicitly dismisses some master-abort patterns caused by VGA/BIOS probing, so “error” does not always mean fatal; `status |= parse_result` depends on bitwise-compatible `MCHK_DISPOSITION_*` values, which is subtle and worth checking in shared headers.
