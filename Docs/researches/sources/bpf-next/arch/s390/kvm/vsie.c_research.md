# Research: sources/bpf-next/arch/s390/kvm/vsie.c

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/kvm/vsie.c`
- Purpose: implements nested virtualization support (“vSIE”) for s390 by shadowing a guest-provided SIE control block and running guest-3 under a host-managed shadow gmap/SIE block.
- Important symbols: `struct vsie_page` is the core per-shadow-page cache containing shadow SCB, pinned original SCB, satellite block GPAs, shadow crypto/facility state, and cached shadow gmap. Major flows: SCB validation/shadowing (`prepare_cpuflags`, `shadow_crycb`, `shadow_scb`, `unshadow_scb`), prefix/shadow-gmap management (`map_prefix`, `acquire_gmap_shadow`, `release_gmap_shadow`, `kvm_s390_vsie_gmap_notifier`), block pinning (`pin_scb`, `pin_blocks`), execution (`do_vsie_run`, `vsie_run`), and cache lifecycle (`get_vsie_page`, `kvm_s390_vsie_init/destroy/kick`).
- Dependencies: deep dependency on KVM/gmap internals, SIE structures, facility bits, guest address accessors, machine-check reinjection, and CPU-feature policies.
- Integration role: this file virtualizes the virtualization engine itself. It mediates what guest-2 is allowed to expose to guest-3 by masking control bits, pinning or shadowing referenced blocks, translating faults back into guest-2 program interrupts/intercepts, and coordinating with shadow gmapped memory.
- Risks: extremely stateful and concurrency-sensitive. `vsie_page` reuse is keyed by SCB GPA and protected by an in-use bit plus radix tree; shadow gmap validity can race with unshadowing; many validity intercept reason codes are hand-coded. Prefix mapping and TX/GS/RI/vector-related satellite blocks have strict alignment and feature dependencies.
- Study notes: start from `kvm_s390_handle_vsie()`, then trace `shadow_scb()` and `vsie_run()`. The overall pattern is “pin original SCB -> shadow/filter capabilities -> run shadow SIE -> unshadow results back.”
