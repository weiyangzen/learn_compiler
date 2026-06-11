# Research: sources/bpf-next/arch/x86/include/asm/atomic64_32.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/atomic64_32.h`
- Purpose: 64-bit atomic implementation for 32-bit x86, mixing `cmpxchg8b` fast paths with 386 emulation alternatives.
- Important symbols: `atomic64_t`, `arch_atomic64_read_nonatomic()`, alternative-dispatch macros `alternative_atomic64`/`__alternative_atomic64`, exported helper declarations like `atomic64_add_return_cx8`, and full API (`arch_atomic64_*`).
- Dependencies/integration: depends on `arch_cmpxchg64`, alternative patching, and out-of-line assembly helpers selected by `CONFIG_X86_CX8` or runtime `X86_FEATURE_CX8`.
- Risks/study notes: `read_nonatomic()` is explicitly only safe to seed unconditional cmpxchg loops; many operations are ABI-sensitive because they call external assembly symbols with fixed register conventions.
