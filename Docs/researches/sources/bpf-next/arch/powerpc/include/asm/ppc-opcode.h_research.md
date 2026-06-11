# Research: sources/bpf-next/arch/powerpc/include/asm/ppc-opcode.h

Source group: `group-000815-9a6350878ba7`
Grouped report: `Docs/researches/groups/group-000815-9a6350878ba7_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/ppc-opcode.h`
Purpose: master catalog of PowerPC register numbers, immediate helpers, opcode fields, raw instruction encodings, and `.long` emission macros for instructions assemblers may not know.

Important symbols/configuration: register aliases (`__REG_*`, `_R*`), immediate extraction helpers (`IMM_*`, `PPC_HA`, etc.), opcode constants (`OP_*`, `OP_19_XOP_*`, `OP_31_XOP_*`), raw builders (`PPC_RAW_*`), and assembly-string wrappers (`PPC_*`).

Dependencies: `asm-const.h`; extensively reused by inline asm, probe logic, code patching, and assembly headers.

Integration role: provides a single source of truth for instruction encodings used by generated code, emulation/decoding, barriers, low-level runtime patching, and compatibility with older toolchains.

Risks: macro density is very high; some raw macros appear typo-prone or inconsistent at a glance, e.g. `PPC_RAW_ERATSX(t, a, w)` references `b` rather than `w`, and `PPC_ERATRE` passes `(a, a, w)` into the raw macro. Those may be latent bugs or unused paths.

Study notes: distinguish numeric opcode constants from full 32-bit instruction words; prefixed-instruction support is present (`PPC_PREFIX_*`, `PPC_RAW_PLXVP_*`), so this header spans old and newer ISA generations.
