# Research: sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptvf_main.c

Source group: `group-001246-6d3d3aec5843`
Grouped report: `Docs/researches/groups/group-001246-6d3d3aec5843_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptvf_main.c`
Purpose: VF PCI driver entrypoint. It initializes PF-VF mailbox transport, registers mailbox interrupts, discovers PF-advertised capabilities, sets up CN10K LMTST support, attaches/configures LFs, registers crypto algorithms, and tears everything down on remove.

Important symbols/configuration: mailbox interrupt enable/disable, `cptvf_register_interrupts()`, mailbox init/destroy, tasklet work init for LF completions, pending-queue allocation, `cptvf_lf_init()/shutdown()`, and PCI probe/remove functions.

Dependencies: common CPT helpers, VF state header, LF utilities, crypto frontend, CN10K support, RVU register macros.

Integration role: this is the VF’s bootstrap layer. It queries PF for engine-group numbers and limits, allocates LFs accordingly, then wires the crypto API frontend onto those hardware queues.

Risks: cleanup mixes mailbox, tasklets, LF hardware state, IRQ affinity, and crypto registration; `cptvf_lf_init()` depends on mailbox replies populating shared `lfs` fields before proceeding; one failed substep must unwind both hardware and software queue state.

Study notes: the high-level order is mailbox ready -> capability query -> optional SGv2 op selection -> LMTST init -> engine-group queries -> LF attach/init -> interrupt/tasklet/pending-queue setup -> crypto registration.
