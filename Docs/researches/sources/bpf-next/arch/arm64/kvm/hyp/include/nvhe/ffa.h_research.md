# Research: sources/bpf-next/arch/arm64/kvm/hyp/include/nvhe/ffa.h

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/include/nvhe/ffa.h`
- Purpose: nVHE FF-A interface declarations.
- Important symbols/config:
  `FFA_MIN_FUNC_NUM`, `FFA_MAX_FUNC_NUM`, `hyp_ffa_init()`, `kvm_host_ffa_handler()`.
- Dependencies/integration:
  intended for host-initiated FF-A handling from EL2; actual implementation is outside this prompt subset.
- Risks:
  function-ID range constants imply explicit filtering responsibility at call sites.
- Study notes:
  only interface visible here; no behavior beyond the exposed contract.
