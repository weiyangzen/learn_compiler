# Research: sources/bpf-next/arch/arm64/kvm/hyp/include/nvhe/trap_handler.h

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/include/nvhe/trap_handler.h`
- Purpose: small helper header for nVHE trap handlers.
- Important symbols/config:
  `cpu_reg()`, `DECLARE_REG(...)`, `inject_host_exception(u64 esr)`.
- Dependencies/integration:
  intended to simplify register extraction from `struct kvm_cpu_context` in EL2 trap handlers.
- Risks:
  thin interface only.
- Study notes:
  mostly convenience macros; real handling lives elsewhere.
