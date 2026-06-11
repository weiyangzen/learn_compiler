# Research: sources/bpf-next/arch/powerpc/include/asm/kvm_ppc.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/kvm_ppc.h`
Top-level PPC KVM API header connecting generic KVM code to PPC emulation, MMU, interrupt, HPT, RTAS, XICS/XIVE, nested, and shared-register helpers. It defines emulation result enums, instruction/MMIO helpers, large `struct kvmppc_ops`, instruction fetch/byteswap logic in `kvmppc_get_last_inst()`, bitfield helpers, host-IPI ordering helpers for HV, and many config-gated inline fallbacks. Integration role is the functional façade over the large state definitions in `kvm_host.h` and subarch headers. Risk/study note: this header mixes pure API with subtle memory-ordering rules and endian-sensitive shared-register accessors, so it is easy to misuse by bypassing helper functions.
