# Research: sources/bpf-next/arch/x86/include/asm/cmpxchg_64.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/cmpxchg_64.h`
- Purpose: 64-bit-specific wrappers for 64-bit cmpxchg plus native 128-bit cmpxchg16b support.
- Important symbols: `arch_cmpxchg64*`, `union __u128_halves`, `arch_cmpxchg128`, `arch_try_cmpxchg128`, `system_has_cmpxchg128()`.
- Dependencies/integration: 64-bit scalar ops reuse generic `arch_cmpxchg`; 128-bit ops require `cmpxchg16b` and fixed register ABI.
- Risks/study notes: 128-bit helpers are especially binary-sensitive and used by higher-level lock-free code only on CX16-capable hardware.
