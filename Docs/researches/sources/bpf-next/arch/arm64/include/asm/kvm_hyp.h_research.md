# Research: sources/bpf-next/arch/arm64/include/asm/kvm_hyp.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/kvm_hyp.h`
- Purpose: declares EL2-facing primitives for register access abstraction, VGIC/timer/sysreg switching, FPSIMD/SVE save/restore, PSCI handling, and nVHE bootstrap.
- Key symbols/config: `read_sysreg_el{0,1,2}` / `write_sysreg_el{0,1,2}` abstract VHE vs nVHE encodings; declarations cover `__guest_enter()`, VGIC save/restore, sysreg save/restore variants, panic paths, and exported sanitized ID register snapshots for nVHE.
- Integration/risk/study: depends on `kvm_host.h`, `alternative.h`, `sysreg.h`; the alternative-patched sysreg accessors are a core portability layer, and wrong EL encoding here would break world-switch correctness.
