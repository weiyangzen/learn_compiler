# Research: sources/bpf-next/arch/x86/coco/tdx/tdcall.S

Source group: `group-000902-6c4431f823ac`
Grouped report: `Docs/researches/groups/group-000902-6c4431f823ac_research.md`

## `sources/bpf-next/arch/x86/coco/tdx/tdcall.S`
Purpose: assembly ABI wrappers around TDX module calls using the `TDCALL` instruction.

Important symbols/configuration: exports `__tdcall`, `__tdcall_ret`, and `__tdcall_saved_ret`; all are built from the shared `TDX_MODULE_CALL` macro in `virt/vmx/tdx/tdxcall.S`. The comments specify register ABI: `fn` in `%rdi`, argument struct in `%rsi`, with variants preserving/outputting different register sets.

Dependencies: included shared assembly macro file, Linux linkage macros, and `asm-offsets.h`.

Integration role: lowest-level guest-to-TDX-module call veneer used by higher-level C helpers in `tdx.c` and `tdx-shared.c`.

Risks: ABI drift between `struct tdx_module_args` and the shared assembly macro would be catastrophic. Callers must choose the correct wrapper depending on whether outputs or all saved registers are needed.

Study notes: this file is small because almost all call mechanics are delegated to the shared VMX/TDX macro implementation.
