# Research: sources/bpf-next/arch/x86/kernel/module.c

Source group: `group-000930-b41cee96495a`
Grouped report: `Docs/researches/groups/group-000930-b41cee96495a_research.md`

## `sources/bpf-next/arch/x86/kernel/module.c`
- Purpose: x86 module-loader backend for ELF relocation application and post-load patching/finalization.
- Key symbols/config: `apply_relocate()` for 32-bit, `apply_relocate_add()`/`clear_relocate_add()` for 64-bit, `module_finalize()`, and `module_arch_cleanup()`.
- Dependencies/integration: couples relocation writes to `memcpy` during early load or `text_poke` under `text_mutex` after formation; post-finalization applies fineIBT/retpolines/returns/call thunks/alternatives/ENDBR sealing/SMP lock alternatives/ORC unwind initialization.
- Risks/study notes: 64-bit relocation targets must be zero before apply and match expected values before clear; unsupported relocations or overflow fail load with explicit diagnostics; there is a special Clang stack-protector GOTPCREL workaround gated by compiler version/config.
