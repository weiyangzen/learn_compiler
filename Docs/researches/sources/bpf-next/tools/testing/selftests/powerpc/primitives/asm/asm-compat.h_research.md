# Research: sources/bpf-next/tools/testing/selftests/powerpc/primitives/asm/asm-compat.h

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/primitives/asm/asm-compat.h`
Purpose: compatibility macros mapping long/pointer-sized PowerPC instructions for 32-bit vs 64-bit and endian variants. Important symbols/config: `PPC_LL`, `PPC_STL`, `PPC_LCMPI`, `PPC_LONG`, `LWZX_BE/LDX_BE/STWX_BE/STDX_BE`, stack constants, and compiler-specific `DS_FORM_CONSTRAINT`. Integration role: foundational include for the userspace primitive test’s inline asm. Risks/study notes: behavior is heavily preprocessor-driven; wrong arch/compiler defines change emitted instructions.
