# Research: sources/bpf-next/arch/csky/abiv1/inc/abi/entry.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv1/inc/abi/entry.h`
- Purpose: ABI v1 exception-entry/save-restore assembly macros plus MMU setup macros.
- Key symbols: `SAVE_ALL`, `RESTORE_ALL`, `SAVE_SWITCH_STACK`, `RESTORE_SWITCH_STACK`, `SETUP_MMU`, `USPTOKSP/KSPTOUSP`.
- Dependencies/integration: used by low-level exception/entry assembly; relies on ABI-v1 register naming and coprocessor ops.
- Risks: stack layout and supervisor/user SP transfer are delicate; mistakes corrupt trap handling.
- Study notes: offsets like `LSAVE_*` are part of the implicit trap-frame ABI.
