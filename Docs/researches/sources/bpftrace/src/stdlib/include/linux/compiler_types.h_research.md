# Research: sources/bpftrace/src/stdlib/include/linux/compiler_types.h

Source group: `group-004696-7184563e4c65`
Grouped report: `Docs/researches/groups/group-004696-7184563e4c65_research.md`

## `sources/bpftrace/src/stdlib/include/linux/compiler_types.h`
- Purpose: main compiler abstraction layer defining sparse annotations, kernel-only attribute composition, inline/notrace behavior, sanitizer interaction, compile-time assertion helpers, and assorted type utilities.
- Important symbols: sparse address-space/locking annotations (`__user`, `__iomem`, `__rcu`, etc.), `BTF_TYPE_TAG`, `__PASTE`, `notrace`, redefined `inline`, sanitizer-adaptive helpers (`__no_kasan_or_inline`, `__no_kcsan`, `__no_sanitize_or_inline`), `__counted_by`, `noinstr`, `__cpuidle`, `__alloc_size`, `__struct_size`, `__same_type`, `__unqual_scalar_typeof`, `compiletime_assert`.
- Dependencies: pulls in `linux/compiler_attributes.h`, then compiler-specific header (`compiler-clang.h` or `compiler-gcc.h`), optionally `asm/compiler.h`; depends on many config macros.
- Integration role: core of the kernel-style portability model; most later headers inherit semantics established here.
- Risks/study notes: this file changes meaning significantly under `__CHECKER__`, `__KERNEL__`, sanitizer builds, and architecture config; understanding which branch is active is essential when reading expanded code.
