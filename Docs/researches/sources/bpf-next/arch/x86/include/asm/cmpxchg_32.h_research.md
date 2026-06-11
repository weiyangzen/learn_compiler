# Research: sources/bpf-next/arch/x86/include/asm/cmpxchg_32.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/cmpxchg_32.h`
- Purpose: 32-bit-specific 64-bit cmpxchg support via `cmpxchg8b` or emulation.
- Important symbols: `union __u64_halves`, `__cmpxchg64`, `__try_cmpxchg64`, emulation-enabled `arch_cmpxchg64`/`arch_try_cmpxchg64`, `system_has_cmpxchg64()`.
- Dependencies/integration: can call `cmpxchg8b_emu` through `ALTERNATIVE` when `CONFIG_X86_CX8` is absent or runtime feature missing.
- Risks/study notes: register allocation is fixed (`a/d` old, `b/c` new); this is critical ABI glue for 64-bit atomics on 32-bit kernels.
