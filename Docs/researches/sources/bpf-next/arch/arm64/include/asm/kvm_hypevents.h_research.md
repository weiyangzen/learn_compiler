# Research: sources/bpf-next/arch/arm64/include/asm/kvm_hypevents.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/kvm_hypevents.h`
- Purpose: declares the actual hyp trace events recorded for arm64 KVM.
- Key symbols/config: `enum hyp_enter_exit_reason` and three `HYP_EVENT`s: `hyp_enter`, `hyp_exit`, and `selftest`; event payloads are tiny (`reason`, `vcpu`, `id`) and use helper stringification functions supplied elsewhere.
- Integration/risk/study: included both by the hyp-side tracing code and the remote-event generator; the main study point is how host/hyp tracing shares event schema through macros.
