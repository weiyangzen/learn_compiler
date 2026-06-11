# Research: sources/bpf-next/arch/powerpc/kvm/book3s_64_entry.S

Source group: `group-000827-210c00e4079b`
Grouped report: `Docs/researches/groups/group-000827-210c00e4079b_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_64_entry.S`
- Purpose: 64-bit Book3S interrupt/hcall entry/exit assembly, including POWER9 HV guest entry/exit fast paths and special “skip” fault recovery.
- Important symbols/config:
  - Common normalized entry points: `kvmppc_hcall`, `kvmppc_interrupt`.
  - Dispatches by `HSTATE_IN_GUEST` into PR vs HV handlers; POWER9 HV exits branch to `kvmppc_p9_exit_*`.
  - “Skip” mode (`KVM_GUEST_MODE_SKIP`) advances `[H]SRR0` past a faulting load attempt used to fetch guest instructions under guest MMU context.
  - POWER9 path:
    - `kvmppc_p9_enter_guest()`
    - `kvmppc_p9_exit_hcall()`
    - `kvmppc_p9_exit_interrupt()`
    - `kvmppc_p9_bad_interrupt()`
  - Secure guest path uses ultravisor `UV_RETURN`.
- Dependencies/integration:
  - Interacts with PACA/HSTATE save areas, exception handlers in `exception-64s.S`, vCPU struct offsets, nested HV/PR modes, and optional UV support.
- Risks:
  - Register normalization and save/restore conventions are dense and highly ABI-sensitive.
  - `kvmppc_p9_bad_interrupt()` is a recovery path for “interrupted before guest entry completed”; correctness is critical but hard to validate.
- Study notes:
  - Read comments carefully; they encode the entry ABI more clearly than the code alone.
  - The skip-mode explanation is important for later MMIO fault handling.
