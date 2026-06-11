# Research: sources/bpf-next/arch/powerpc/boot/ppc_asm.h

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/ppc_asm.h`
Purpose: shared low-level assembly definitions. Key symbols: register names, special SPR numbers, `FIXUP_ENDIAN`, `MFTBL/MFTBU`, `LOAD_REG_ADDR`. Dependencies: build config such as `CONFIG_PPC64_BOOT_WRAPPER` and `CONFIG_PPC_8xx`. Role: binary-interface foundation for entry heads, cache/timer code, OPAL calls, and string/misc assembly. Risks/study: macro behavior varies materially by build config and ABI.
