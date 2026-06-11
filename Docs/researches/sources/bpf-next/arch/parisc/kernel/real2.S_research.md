# Research: sources/bpf-next/arch/parisc/kernel/real2.S

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/real2.S`
- Purpose/integration: Low-level real-mode call machinery for invoking firmware/IODC/PDC code from virtual-mode kernel context, including 32-bit and 64-bit entry paths plus mode-switch RFIs.
- Key symbols/deps/risks/study notes: `real32_call_asm`, `real64_call_asm`, `save_control_regs`, `restore_control_regs`, `rfi_virt2real`, `rfi_real2virt`, `__canonicalize_funcptr_for_compare` depend on PA-RISC PSW/control-register semantics and assembly macros from `asm/assembly.h`. Main study point is the exact mode transition sequence and saved control registers; visible risk is `save_cr_space` being a single global scratch buffer, which would be unsafe if concurrent real-mode calls can happen.
