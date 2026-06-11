# Research: sources/bpf-next/arch/powerpc/kvm/book3s.h

Source group: `group-000827-210c00e4079b`
Grouped report: `Docs/researches/groups/group-000827-210c00e4079b_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s.h`
- Purpose: Small internal header declaring Book3S PR/HV MMU and interrupt helper entry points.
- Important symbols/config:
  - Declares HV memslot aging/unmap helpers.
  - Declares PR MMU lifecycle/emulation helpers and PR init/exit.
  - Provides `kvmppc_emulate_tabort()` stub when TM is disabled.
  - Declares HV interrupt/MSR helpers `kvmppc_set_msr_hv()` and `kvmppc_inject_interrupt_hv()`.
- Dependencies/integration:
  - Shared by multiple Book3S C files to avoid direct backend coupling.
- Risks:
  - Thin header; main risk is that backend split is implicit and easy to misread without the Makefile/Kconfig context.
- Study notes:
  - Use as a quick map of cross-file interfaces, especially PR MMU entry points.
