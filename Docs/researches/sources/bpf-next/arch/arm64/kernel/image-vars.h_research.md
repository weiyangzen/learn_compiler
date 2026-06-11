# Research: sources/bpf-next/arch/arm64/kernel/image-vars.h

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/image-vars.h`
Purpose: linker-script-only symbol export/alias layer for image header generation, EFI stub visibility, PI startup code, and KVM nVHE symbol namespaces. Important macros are `PI_EXPORT_SYM()` / `__PI_EXPORT_SYM()`, `PROVIDE(__efistub_...)`, and many `KVM_NVHE_ALIAS(...)` exports. Dependencies are linker script context, resolved section symbols, and namespace conventions used by EFI stub, PI code, and nVHE code. Integration role: this file is ABI glue between separately linked/startup-address-space components that cannot directly reference arbitrary kernel symbols. Risks are exporting symbols from mutable/forbidden sections, circular linker dependencies, and toolchain quirks (special `ASSERT` handling for old LLD). Study notes: treat it as a manifest of legal cross-domain symbol access.
