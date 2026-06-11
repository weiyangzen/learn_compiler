# Research: sources/bpf-next/arch/x86/entry/entry_64_fred.S

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/entry_64_fred.S`
- Purpose and key symbols: raw FRED assembly entry/exit layer; `FRED_ENTER/FRED_EXIT` normalize a FRED stack frame into `pt_regs`, with `asm_fred_entrypoint_user`, `asm_fred_entrypoint_kernel`, and KVM helper `asm_fred_entry_from_kvm`.
- Dependencies, integration, risks, study notes: hands off to C dispatchers `fred_entry_from_user`, `fred_entry_from_kernel`, and `__fred_entry_from_kvm`; layout is constrained by FRED hardware (`4K` alignment, kernel slot at `+256`, `ERETU/ERETS` semantics); risk is that frame shape/alignment is architectural, so any mismatch breaks return or unwinding.
