# Research: sources/bpf-next/arch/m68k/include/asm/fpu.h

Source group: `group-000760-5e17a3562d65`
Grouped report: `Docs/researches/groups/group-000760-5e17a3562d65_research.md`

## `sources/bpf-next/arch/m68k/include/asm/fpu.h`
Purpose: defines `FPSTATESIZE`, the maximum saved FPU state size, entirely from Kconfig-selected CPU/FPU variants. The main configuration points are `CONFIG_M68020/030/040/060`, `CONFIG_M68KFPU_EMU`, and `CONFIG_COLDFIRE && CONFIG_MMU`, with fallback `0` when no FPU state exists. Integration role is ABI-facing sizing for task/thread state and save/restore code. Risk/study note: this constant must stay synchronized with real save-frame layouts and with structures referenced by the emulator/switch code.
