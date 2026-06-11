# Research: sources/bpf-next/arch/x86/kernel/unwind_guess.c

Source group: `group-000933-f331f33ce8d3`
Grouped report: `Docs/researches/groups/group-000933-f331f33ce8d3_research.md`

## `sources/bpf-next/arch/x86/kernel/unwind_guess.c`
Purpose: minimal fallback unwinder that scans stack memory for plausible kernel return addresses instead of using frame pointers or ORC metadata.

- Important symbols: `state->sp`, `unwind_get_return_address()`, `unwind_next_frame()`, `__unwind_start()`.
- Implementation: linearly walks words on the current/next stack regions and treats any `__kernel_text_address()` value as a return address candidate.
- Dependencies: stack metadata via `get_stack_info()` and return-address recovery via `unwind_recover_ret_addr()`.
- Integration role: lowest-fidelity unwind backend; provides the same exported interface as other unwinders with almost no structural assumptions.
- Risks: heuristic-only, high false-positive potential, no return-address pointer support, and limited diagnostic value beyond rough stack sampling.
- Study notes: useful mainly as a contrast with `unwind_frame.c` and `unwind_orc.c`; correctness relies far more on address plausibility than call-frame structure.
