# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/hyp-main.c

Source group: `group-000737-4c5140e6d8a0`
Grouped report: `Docs/researches/groups/group-000737-4c5140e6d8a0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/hyp-main.c`
- Purpose: main host-trap dispatcher and host hypercall router inside nVHE, plus host/guest vCPU state synchronization for pKVM and tracing hooks.
- Important symbols/config: many `handle___...` functions implement host HVC services; `host_hcall[]` maps SMCCC IDs to handlers; `handle_host_hcall()` gates early vs post-init pKVM calls; `handle_host_smc()` routes PSCI, FF-A, or raw SMC passthrough; `handle_trap()` dispatches by ESR class.
- Dependencies/integration: ties together `mem_protect.c`, `pkvm.c`, TLB helpers, VGIC helpers, tracing, timer, `kvm_host_psci_handler()`, and `kvm_host_ffa_handler()`. Assembly entry `__host_exit` lands here.
- Risks/study notes: the host hypercall ABI is table-driven and must stay aligned with SMCCC ID definitions; many handlers trust host pointers only after `kern_hyp_va()`/pinning or pKVM checks; MTE sysreg handling explicitly synthesizes UNDEF for trapped host accesses.
