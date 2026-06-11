# Research: sources/bpf-next/tools/testing/selftests/powerpc/primitives/asm/ppc_asm.h

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/primitives/asm/ppc_asm.h`
Purpose: large imported PowerPC asm convenience header covering register save/restore macros, stack-frame helpers, feature-fixup glue, address-load helpers, endianness trampolines, and function entry macros. Important symbols/config: `FUNC_START`, `OP_REGS`, `SAVE_GPRS/REST_GPRS`, `LOAD_REG_IMMEDIATE`, `LOAD_REG_ADDR`, `PPC_CREATE_STACK_FRAME`, and many architecture/config branches. Integration role: general-purpose asm toolkit backing the primitive test and sibling asm snippets. Risks/study notes: only a small subset is likely needed here, but the header drags in many config assumptions and empty placeholder headers.
