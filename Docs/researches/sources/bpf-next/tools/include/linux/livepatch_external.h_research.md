# Research: sources/bpf-next/tools/include/linux/livepatch_external.h

Source group: `group-004419-4a0f10ed4d90`
Grouped report: `Docs/researches/groups/group-004419-4a0f10ed4d90_research.md`

## `sources/bpf-next/tools/include/linux/livepatch_external.h`
Purpose: external livepatch metadata ABI for patch-generation tooling, especially objtool. Important symbols: section/symbol prefixes (`KLP_RELOC_SEC_PREFIX`, `KLP_SYM_PREFIX`, callback prefixes), callback typedefs, `struct klp_callbacks`, `struct klp_func_ext`, and `struct klp_object_ext`. Dependencies/integration: includes `linux/types.h`; comments say these compact structs are emitted by tooling then consumed by the livepatch module. Risk/study note: structure layout and prefix strings are compatibility-critical across tool/kernel boundaries.
