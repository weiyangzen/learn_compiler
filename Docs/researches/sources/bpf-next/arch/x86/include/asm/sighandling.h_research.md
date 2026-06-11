# Research: sources/bpf-next/arch/x86/include/asm/sighandling.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/sighandling.h`
- Signal-delivery helper declarations plus `FIX_EFLAGS` mask and `prevent_single_step_upon_eretu()`.
- Integration spans signal frame construction and FRED-specific single-step behavior on sigreturn. Risk: FRED `swevent` manipulation is subtle debugger-facing behavior; callers must invoke it before restoring original state.
