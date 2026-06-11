# Research: sources/bpf-next/arch/arm/net/bpf_jit_32.c

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/net/bpf_jit_32.c`
Purpose: full 32-bit ARM eBPF JIT compiler translating verifier-approved eBPF into ARM instructions with prologue/epilogue generation, register mapping, helper calls, branches, loads/stores, and tail calls. Important symbols: `struct jit_ctx`, `bpf2a32` register map, `emit*` helpers, `build_prologue`, `build_epilogue`, `build_insn`, `build_body`, `bpf_int_jit_compile`; feature handling depends on `__LINUX_ARM_ARCH__`, `CONFIG_FRAME_POINTER`, `CONFIG_AEABI`, and runtime `elf_hwcap`. Dependencies/integration: uses `asm/opcodes.h`, cache flush APIs, BPF core types/helpers, and `bpf_jit_binary_alloc/lock_ro`; helper calls go through `__bpf_call_base`, division/modulo may use local C wrappers, and ARMv7 can use native `UDIV/SDIV`. Risks/study notes: this is ABI-sensitive and complex; stack layout, stacked pseudo-register handling, literal-pool overflow on pre-v7, jump offset calculation, and unsupported opcodes (`PSEUDO_FUNC`, atomics, pseudo-calls) are the main study points.
