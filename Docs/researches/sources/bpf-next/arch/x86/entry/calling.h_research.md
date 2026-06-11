# Research: sources/bpf-next/arch/x86/entry/calling.h

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/entry/calling.h`
Purpose: shared assembly macro header defining x86 calling conventions, register save/restore helpers, CR3/PTI switching, IBRS/swapgs mitigations, per-CPU base loading, and thunk generators.

Important symbols/configuration: on x86_64 it defines `PUSH_REGS`, `CLEAR_REGS`, `POP_REGS`, PTI helpers (`SWITCH_TO_KERNEL_CR3`, `SWITCH_TO_USER_CR3*`, `PARANOID_RESTORE_CR3`), mitigation helpers (`IBRS_ENTER/EXIT`, `FENCE_SWAPGS_*`), and per-CPU GSBASE helpers. It also contains 32-bit variants for `THUNK` and common `STACKLEAK_ERASE`/`GET_PERCPU_BASE` logic.

Dependencies/integration: included by [entry.S] and [entry_32.S]; relies on many asm headers for unwind hints, MSRs, speculation mitigations, percpu offsets, and CPUID feature alternatives.

Risks/study notes: this is policy-heavy infrastructure, not just convenience macros. Many macros compile to nothing depending on config bits, so reasoning about actual code requires following `CONFIG_*` and `ALTERNATIVE` conditions.
