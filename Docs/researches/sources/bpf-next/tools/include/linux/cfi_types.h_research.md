# Research: sources/bpf-next/tools/include/linux/cfi_types.h

Source group: `group-004419-4a0f10ed4d90`
Grouped report: `Docs/researches/groups/group-004419-4a0f10ed4d90_research.md`

## `sources/bpf-next/tools/include/linux/cfi_types.h`
Purpose: tool-side bridge for Clang KCFI metadata in both assembly and C. Important symbols: `SYM_TYPED_ENTRY`, `SYM_TYPED_START`, `SYM_TYPED_FUNC_START`, and `DEFINE_CFI_TYPE`; behavior is split by `__ASSEMBLY__` and `CONFIG_CFI`, with inline asm emitting/consuming `__kcfi_typeid_<name>` symbols. Dependencies/integration: assembly path pulls in `linux/linkage.h`; C path expects `__ADDRESSABLE`, `u32`, and compiler-generated KCFI symbols from surrounding kernel headers. Risk/study note: this is ABI-sensitive to clang KCFI symbol naming and section placement.
