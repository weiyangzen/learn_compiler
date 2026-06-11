# Research: sources/bpf-next/arch/arm64/include/asm/asm-uaccess.h

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/include/asm/asm-uaccess.h`
- Purpose: assembly macros for enabling/disabling user access and generating fault-tolerant unprivileged loads/stores.
- Important symbols/config: `uaccess_ttbr0_disable/enable`, `USER`, `USER_CPY`, `user_ldp`, `user_stp`, `user_ldst`; PAN handling is conditional on `CONFIG_ARM64_SW_TTBR0_PAN` and `ARM64_HAS_PAN`. Dependencies include alternatives, extable helpers, MMU constants, and task/thread offsets. Risks/study notes: software PAN path disables IRQs around TTBR updates to avoid preemption hazards; generated uaccess sequences rely on paired extable entries because LDTR/STTR lack post-increment forms.
