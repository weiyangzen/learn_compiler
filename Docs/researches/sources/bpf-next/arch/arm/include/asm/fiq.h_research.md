# Research: sources/bpf-next/arch/arm/include/asm/fiq.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/fiq.h`
Purpose: FIQ ownership and register-save interface. Key symbols are `struct fiq_handler`, claim/release/setup APIs, enable/disable helpers, and `set_fiq_regs`/`get_fiq_regs` wrappers around assembly helpers. Depends on `pt_regs`; this exposes the dedicated fast-interrupt path to drivers/platform code. Risks/study: header explicitly warns FIQ banked registers are not preserved across suspend/resume.
