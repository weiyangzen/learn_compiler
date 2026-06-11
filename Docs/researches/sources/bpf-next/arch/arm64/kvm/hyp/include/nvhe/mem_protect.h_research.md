# Research: sources/bpf-next/arch/arm64/kvm/hyp/include/nvhe/mem_protect.h

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/include/nvhe/mem_protect.h`
- Purpose: pKVM memory-protection API and host stage-2 ownership manager interface.
- Important symbols/config:
  `struct host_mmu`, `enum pkvm_component_id`, many `__pkvm_*share*/*donate*/*reclaim*` operations, `host_stage2_*`, `__load_host_stage2()`.
- Dependencies/integration:
  central interface for host/hyp/guest page ownership transitions, host stage-2 setup, memcache refill, and poisoned/reclaim paths.
- Risks:
  these APIs encode pKVM’s core security model; ownership/protection mistakes can break isolation.
  lock ordering is explicit via `pkvm_component_id`, suggesting deadlock sensitivity.
- Study notes:
  header is interface-heavy; pair with `nvhe/memory.h` for state encoding semantics.
