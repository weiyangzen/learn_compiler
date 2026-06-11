# Research: sources/bpf-next/arch/sh/include/asm/futex.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/futex.h`
- Purpose/key symbols: Top-level SH futex atomic ops chooser. Selects one backend by config, wraps access checks in `futex_atomic_cmpxchg_inatomic()`, and implements `arch_futex_atomic_op_inuser()` for `SET/ADD/OR/ANDN/XOR`.
- Dependencies/integration/risks: Depends on Linux futex API, uaccess, errno, and the backend-specific cmpxchg header. Risk is configuration exclusivity: unsupported SMP CPU mixes fail at compile time with `#error`.
