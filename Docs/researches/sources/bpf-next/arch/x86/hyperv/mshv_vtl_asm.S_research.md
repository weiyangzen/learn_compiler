# Research: sources/bpf-next/arch/x86/hyperv/mshv_vtl_asm.S

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/hyperv/mshv_vtl_asm.S`
- Purpose: noinstr assembly for switching execution between VTLs via a static-call hypercall entry.
- Important symbols/config: `__mshv_vtl_return_call`, use of generated `MSHV_VTL_CPU_CONTEXT_*` offsets, save/restore of callee-saved registers and `cr2`, and addressable reference to `__SCK____mshv_vtl_return_hypercall`.
- Dependencies/integration: called by `mshv_vtl_return_call()` in `hv_vtl.c`; the target hypercall trampoline is installed via static call init.
- Risks/study notes: comments explicitly rely on NMI handlers preserving `cr2`; instrumentation is forbidden. The function both writes guest register state into the context struct and restores host callee-saved state manually.
