# Research: sources/bpf-next/arch/powerpc/kernel/epapr_hcalls.S

Source group: `group-000819-b0a3fb2b2482`
Grouped report: `Docs/researches/groups/group-000819-b0a3fb2b2482_research.md`

## `sources/bpf-next/arch/powerpc/kernel/epapr_hcalls.S`
- Purpose: provides patchable ePAPR hypercall entry stubs, including an idle hypercall loop on non-`CONFIG_PPC64`.
- Important symbols: `epapr_ev_idle`, `epapr_ev_idle_start`, and exported `epapr_hypercall_start`.
- Configuration/dependencies: uses `EV_HCALL_TOKEN(EV_IDLE)`, thread-local flags (`_TLF_NAPPING`), and is designed to be rewritten by runtime text patching from `epapr_paravirt.c`.
- Integration role: before patching, the stubs return `-1`; after patching, they become the architecture’s concrete hypercall instruction sequences and optional idle call path.
- Risks: correctness depends on the instruction footprint matching the patcher’s expectations; the idle path deliberately loops to tolerate spurious hypervisor wakeups and only exits via exception handling that notices `_TLF_NAPPING`.
- Study notes: the placeholder body is exactly a few instructions plus `blr`, which makes it suitable for DT-provided instruction replacement.
