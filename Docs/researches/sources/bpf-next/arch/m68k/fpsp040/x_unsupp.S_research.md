# Research: sources/bpf-next/arch/m68k/fpsp040/x_unsupp.S

Source group: `group-000756-3aebb99b2787`
Grouped report: `Docs/researches/groups/group-000756-3aebb99b2787_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/x_unsupp.S`
Handles unsupported data-type exceptions (packed, denormal, unnormalized) by fetching operands, normalizing/unpacking with `get_op`, restoring the operation with `res_func`, and then returning through `gen_except` so the 68040 can complete execution. It depends on `fpsp_fmt_error`, `get_op`, and `res_func`; the main risk is that it preserves condition-code bits differently for `fmove out`, so consumers need to understand that this path is partly “repair and retry” rather than full emulation.
