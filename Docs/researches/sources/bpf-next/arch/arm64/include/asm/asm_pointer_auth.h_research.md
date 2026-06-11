# Research: sources/bpf-next/arch/arm64/include/asm/asm_pointer_auth.h

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/include/asm/asm_pointer_auth.h`
- Purpose: assembly helpers for installing kernel/user pointer-authentication keys and enabling PAuth controls.
- Important symbols/config: `ptrauth_keys_install_kernel*`, `ptrauth_keys_install_user`, `ptrauth_keys_init_cpu`, with heavy `CONFIG_ARM64_PTR_AUTH*` and `ARM64_HAS_ADDRESS_AUTH` gating. Dependencies include thread key layout offsets and sysreg definitions for APIA key registers. Risks/study notes: macros are mostly no-ops when configs/features are absent; CPU init path manually inspects ISA feature fields before setting `SCTLR_EL1` enable bits.
