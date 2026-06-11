# Research: sources/bpf-next/arch/powerpc/include/asm/asm-compat.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/asm-compat.h`
Purpose: Unifies inline-asm mnemonic strings and ABI constants across 32-bit and 64-bit PowerPC.

Important symbols/configuration: Macros like `PPC_LL`, `PPC_STL`, `PPC_LLARX`, `PPC_STLCX`, `PPC_LR_STKOFF`, `PPC_MIN_STKFRM`; big-endian adjusted load/store aliases (`LWZX_BE`, `LDX_BE`, etc.); `DS_FORM_CONSTRAINT` differs for Clang vs GCC.

Dependencies: `asm-const.h`, `asm/types.h`, `asm/ppc-opcode.h`, compiler config.

Integration role: Centralizes opcode spelling so headers like `atomic.h` and `bitops.h` can emit portable inline assembly.

Risks: Wrong mnemonic/constraint mapping breaks codegen subtly. The 32/64 split also defines stack frame ABI constants used by assembly glue.

Study notes: Read alongside inline-asm heavy headers to decode macro-expanded instructions.
