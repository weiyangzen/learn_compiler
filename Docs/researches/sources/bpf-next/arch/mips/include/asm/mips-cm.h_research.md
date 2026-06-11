# Research: sources/bpf-next/arch/mips/include/asm/mips-cm.h

Source group: `group-000775-5f25c565feac`
Grouped report: `Docs/researches/groups/group-000775-5f25c565feac_research.md`

## `sources/bpf-next/arch/mips/include/asm/mips-cm.h`
Purpose: Coherence Manager (CM) register API, accessors, bitfields, and helper logic. Important pieces are the external CM base pointers/state, GCR accessor-generation macros, many GCR/Cx register definitions, helpers such as `mips_cm_present()`, `mips_cm_l2sync()`, `mips_cm_revision()`, `mips_cm_max_vp_width()`, and redirect-region locking APIs; dependencies are `mips-cps.h` inclusion, `CPS_ACCESSOR_*`, bitfield helpers, CPU topology helpers, and raw IO. Integration is central to multi-core/cluster coherence, error reporting, L2 sync, GIC/CPC discovery, and other-core register access; risks are global shared-state access, conditional behavior on CM revision width, and the need to respect lock/unlock protocols around redirect registers.
