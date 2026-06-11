# Research: sources/bpf-next/arch/arm64/kernel/static_call.c

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/static_call.c`
Purpose: arm64 backend for static call retargeting. `arch_static_call_transform()` decodes the trampoline’s `ADRP` plus immediate sequence to locate the embedded function-pointer literal, then writes either the new target or `__static_call_return0` via `aarch64_insn_write_literal_u64()`. Dependencies are arm64 instruction decode helpers in `asm/text-patching.h`, little-endian instruction fetches, and the fixed trampoline layout. Risk: this does not patch the callsite directly, so any trampoline codegen change can invalidate the literal-address decode logic.
