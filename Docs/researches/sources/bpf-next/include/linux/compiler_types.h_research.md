# Research: sources/bpf-next/include/linux/compiler_types.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/compiler_types.h`
Purpose: foundational compiler abstraction layer defining address-space annotations, compiler feature fallbacks, instrumentation-related attributes, compile-time assertions, and assorted type utilities.

- Important symbols: `__has_builtin` fallback, `auto` alias to `__auto_type`, sparse address-space markers (`__user`, `__iomem`, `__percpu`, `__rcu`), inclusion of compiler-specific headers, `notrace`, `__naked`, inline semantics, sanitizer helper attributes, `__counted_by*`, `noinstr`, `__alloc_size`, `__struct_size`, `__flex_counter`, `asm_inline`, `__same_type`, `__unqual_scalar_typeof`, `compiletime_assert`.
- Configuration: extensive branching on `__CHECKER__`, `__KERNEL__`, compiler family, sanitizer state, `CONFIG_*` feature tests, endianness, LTO/dead-code elimination.
- Dependencies: includes `compiler-context-analysis.h`, `compiler_attributes.h`, compiler-family headers, and optional `asm/compiler.h`.
- Integration role: this is the root contract for most compiler- and analysis-related kernel macros; virtually all other headers depend on it transitively.
- Risks: extremely configuration-sensitive; many definitions change semantics between sparse, GCC, Clang, and sanitizer builds. ABI/layout helpers like `__counted_by` and address-space annotations are especially delicate.
- Study notes: this file combines both language abstraction and instrumentation policy. It is one of the key headers to understand before reading other kernel macros.
