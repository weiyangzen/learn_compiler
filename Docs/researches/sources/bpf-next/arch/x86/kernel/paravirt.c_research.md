# Research: sources/bpf-next/arch/x86/kernel/paravirt.c

Source group: `group-000931-b7b7fbdb50d4`
Grouped report: `Docs/researches/groups/group-000931-b7b7fbdb50d4_research.md`

## `sources/bpf-next/arch/x86/kernel/paravirt.c`
- Purpose: defines the default “bare hardware” paravirtual ops table and minimal native assembly helpers used when no hypervisor overrides exist.
- Important symbols/config: `pv_info`, `pv_ops`, `default_banner()`, `paravirt_ret0`, `_paravirt_ident_64`, `pv_native_*` helpers. `CONFIG_PARAVIRT_XXL` controls most CPU/MMU/IRQ op exposure.
- Dependencies/integration: exports the paravirt patch template consumed by x86 paravirt call sites; wraps native CR/MSR/descriptor/TLB operations in function-pointer-friendly form, including callee-save annotations for patching.
- Risks: this is ABI-heavy: op signatures, section placement (`.entry.text`, `.noinstr.text`), and callee-save wrappers must match paravirt patch machinery exactly.
- Study notes: read as the default vtable for x86 paravirt; actual hypervisors replace selected function pointers rather than redefining every caller.
