# Research: sources/bpf-next/arch/arm/nwfpe/entry.S

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/nwfpe/entry.S`
Purpose: assembly trap entry and dispatch path for the NWFPE emulator and coprocessor undefined-instruction handling. Important symbols: `nwfpe_enter`, `call_fpe`, `do_fpe`, `fp_enter`, and fixup labels for user faults; it loops over consecutive FP instructions to amortize trap overhead. Dependencies/integration: interacts with kernel exception entry state (`struct pt_regs` offsets), `arm_check_condition`, `EmulateAll`, user access helpers, and `fp_enter` patching from `fpmodule.c`. Risks/study notes: control-flow is subtle because success returns through `r9` and failure through `lr`; fixup sections and user access semantics are critical.
