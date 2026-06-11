# Research: sources/bpf-next/arch/x86/include/asm/linkage.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/linkage.h`
- Purpose: x86 linkage/assembly helper header controlling alignment, return sequences, CFI/KCFI symbol layout, ENDBR emission, and symbol-start macros.
- Key symbols/config: `notrace`, `_THIS_IP_`, `asmlinkage` for 32-bit, `RET`/`ASM_RET`, alignment macros, `CFI_PRE_PADDING` / `CFI_POST_PADDING`, `SYM_TYPED_FUNC_START`, `SYM_FUNC_START*`, `SYM_PIC_ALIAS`.
- Dependencies/integration: tied to CET/IBT (`asm/ibt.h`), call padding, rethunk/SLS mitigations, assembler symbol macros, and vDSO/export build modes.
- Risks: highly toolchain/linker sensitive; wrong macro use can break function alignment, CFI metadata, ENDBR placement, or return-thunk mitigation.
- Study notes: important when reading x86 assembly entry code or unwindable text. The long comment on CFI symbol layout explains why padding placement changes under `CONFIG_CALL_PADDING`.
