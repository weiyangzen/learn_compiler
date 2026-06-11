# Research: sources/bpf-next/arch/x86/kernel/fred.c

Source group: `group-000929-69dbe7f76765`
Grouped report: `Docs/researches/groups/group-000929-69dbe7f76765_research.md`

## `sources/bpf-next/arch/x86/kernel/fred.c`
- Purpose: early CPU-side setup for Intel FRED exception/event delivery, including stack-level policy and MSR programming.
- Important symbols/configuration: per-CPU `fred_rsp0`, stack-level constants (`FRED_DB_STACK_LEVEL`, `FRED_NMI_STACK_LEVEL`, `FRED_MC_STACK_LEVEL`, `FRED_DF_STACK_LEVEL`), and `FRED_STKLVL()` bit packing into `MSR_IA32_FRED_STKLVLS`.
- `cpu_init_fred_exceptions()`: initializes `SS` to `__KERNEL_DS`, programs `MSR_IA32_FRED_CONFIG`, zeroes stack-level/RSP1-3 MSRs, restores cached `RSP0`, enables `CR4.FRED`, invalidates the IDT, and disables legacy 32-bit fast syscall capabilities.
- `cpu_init_fred_rsps()`: binds debug/NMI/machine-check/double-fault vectors to FRED stack levels and points RSP1-3 at IST tops.
- Dependencies/integration: relies on `asm_fred_entrypoint_user`, IST helpers, CR4/FRED MSRs, and later CPU entry-area setup. It is part of the exception-entry transition away from IDT-based delivery.
- Risk/study note: comments highlight subtle SS mismatch behavior across context switches before first user entry; this file is mostly policy/MSR wiring, not handler logic.
