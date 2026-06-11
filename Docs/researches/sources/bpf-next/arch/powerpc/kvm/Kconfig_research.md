# Research: sources/bpf-next/arch/powerpc/kvm/Kconfig

Source group: `group-000827-210c00e4079b`
Grouped report: `Docs/researches/groups/group-000827-210c00e4079b_research.md`

## `sources/bpf-next/arch/powerpc/kvm/Kconfig`
- Purpose: Configuration surface for PowerPC KVM variants, handlers, accelerators, timing/debug options, and interrupt models.
- Important symbols/config:
  - Top-level enables: `VIRTUALIZATION`, hidden `KVM`.
  - Major variants:
    - `KVM_BOOK3S_32`
    - `KVM_BOOK3S_64`
    - `KVM_BOOK3S_64_HV`
    - `KVM_BOOK3S_64_PR`
    - `KVM_E500V2`
    - `KVM_E500MC`
  - Capability/helper symbols: `KVM_BOOK3S_*_HANDLER`, `KVM_BOOK3S_PR_POSSIBLE`, `KVM_BOOK3S_HV_POSSIBLE`, `KVM_BOOKE_HV`.
  - Interrupt controller options: `KVM_MPIC`, `KVM_XICS`, hidden `KVM_XIVE`.
  - Performance/debug options: `KVM_BOOK3S_HV_P9_TIMING`, `KVM_BOOK3S_HV_P8_TIMING`, `KVM_EXIT_TIMING`, `KVM_BOOK3S_HV_NESTED_PMU_WORKAROUND`, `KVM_BOOK3S_HV_PMU`.
- Dependencies/integration:
  - Drives object selection in `arch/powerpc/kvm/Makefile`.
  - Encodes architectural constraints such as PR mode requiring hash MMU and HV mode requiring `PPC_POWERNV`.
- Risks:
  - Several selects imply runtime behavior changes on the host, e.g. PR mode affecting SCV/AIL behavior on pseries.
- Study notes:
  - Read this before the Makefile; it explains why multiple mutually-overlapping KVM binaries and builtins exist.
