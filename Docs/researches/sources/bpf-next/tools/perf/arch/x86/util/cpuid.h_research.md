# Research: sources/bpf-next/tools/perf/arch/x86/util/cpuid.h

Source group: `group-004438-debde4d4535b`
Grouped report: `Docs/researches/groups/group-004438-debde4d4535b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/util/cpuid.h`
- Purpose: inline CPUID helper that is safe across 32-bit/64-bit and PIC-sensitive builds.
- Important symbols: `cpuid(op, op2, a, b, c, d)` preserves `%ebx/%rbx` before executing the instruction, returning outputs through the provided pointers. `get_cpuid_0()` is declared for the implementation in `header.c`.
- Key implementation detail: on x86-64 it moves `%rbx` to `%rdi`, issues `cpuid`, then swaps back; on 32-bit it `pushl`/`popl`s `%ebx` and routes the `ebx` result via `%edi`. The comment explains why `%ebx/%rbx` must be preserved in PIC and dynamic stack-allocation scenarios.
- Dependencies: inline asm ABI assumptions and the C compiler’s register constraint handling (`"=D"` for the saved/result `b` output).
- Integration role: foundational low-level helper for CPU/vendor/capability discovery throughout the x86 perf code.
- Risks: any constraint or register-preservation mistake here would corrupt callers broadly. The implementation is intentionally architecture-specific and delicate because CPUID clobbers a register the toolchain may rely on.
- Study notes: this file is small but critical. The preservation strategy is the main thing to understand.
