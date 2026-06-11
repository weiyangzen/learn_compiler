# Research: sources/bpf-next/arch/powerpc/kernel/prom_entry_64.S

Source group: `group-000823-18e1fed1feaa`
Grouped report: `Docs/researches/groups/group-000823-18e1fed1feaa_research.md`

## `sources/bpf-next/arch/powerpc/kernel/prom_entry_64.S`
Purpose: 64-bit trampoline for entering Open Firmware/PROM code that runs in 32-bit mode and returning safely to the kernel.

Important symbols/configuration: `_GLOBAL(enter_prom)` saves LR, stack, caller-sensitive high halves, CR/MSR, switches SRR0/SRR1 to firmware entry, and returns via label `1`; `CONFIG_PPC_BOOK3E_64` changes the MSR/RFI path; `FIXUP_ENDIAN`, `SAVE_GPR`, `SAVE_NVGPRS`, and `RFI_TO_KERNEL` are architecture macros.

Dependencies/integration: called only by `call_prom()` in `prom_init.c`; relies on PowerPC exception/MSR conventions and shared stack frame offsets from asm headers.

Risks: any register-save omission or endian/MSR mistake corrupts boot irrecoverably; comments note PROM clobbers upper 32 bits, so the save set is ABI-critical.

Study notes: this is the lowest-level contract behind all OF calls on ppc64; read it together with `call_prom()`.
