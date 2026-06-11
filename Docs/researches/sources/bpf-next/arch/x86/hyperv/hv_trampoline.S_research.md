# Research: sources/bpf-next/arch/x86/hyperv/hv_trampoline.S

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/hyperv/hv_trampoline.S`
- Purpose: low-level crash/devirtualization trampoline entered by Hyper-V in 32-bit protected mode, restoring long mode and jumping back into kernel C code.
- Important symbols/config: `hv_crash_asm32`, `hv_crash_asm64`, fixed `HV_CRASHDATA_OFFS_*` offsets into `hv_crash_tramp_data`, MSR/CR0/CR3/CR4/EFER manipulation, far jump to load a 64-bit code segment.
- Dependencies/integration: exact ABI match with `hv_crash.c` trampoline data layout and `HVCALL_DISABLE_HYP_EX` callback expectations.
- Risks/study notes: cannot use normal symbol-relative/kernel address assumptions because code is copied below 4G and executed after devirtualization in a restricted environment. Offsets must stay synchronized with C `BUILD_BUG_ON` checks.
