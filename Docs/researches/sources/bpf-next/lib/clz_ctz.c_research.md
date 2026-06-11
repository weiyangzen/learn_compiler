# Research: sources/bpf-next/lib/clz_ctz.c

Source group: `group-003957-323807b0831a`
Grouped report: `Docs/researches/groups/group-003957-323807b0831a_research.md`

## `sources/bpf-next/lib/clz_ctz.c`
- Purpose: libgcc-style fallback symbols for count-leading/trailing-zero builtins.
- Important symbols: weak exported `__ctzsi2`, `__clzsi2`, `__clzdi2`, `__ctzdi2`.
- Dependencies/config: implemented in terms of kernel bit helpers `__ffs`, `fls`, `fls64`, `__ffs64`; arch code may override due to `__weak`.
- Integration role: satisfies compiler-emitted helper calls on targets lacking inline instruction support.
- Risks: zero-input behavior follows underlying helpers; callers are normally compiler-generated with builtin preconditions.
- Study notes: these are ABI support symbols more than kernel APIs.
