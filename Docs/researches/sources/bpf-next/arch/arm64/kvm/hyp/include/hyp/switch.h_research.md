# Research: sources/bpf-next/arch/arm64/kvm/hyp/include/hyp/switch.h

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/include/hyp/switch.h`
- Purpose: large inline policy/mechanism layer for hyp guest switching, trap activation, lazy FP handling, trap-side fixups, and selected in-hyp emulation.
- Important symbols/config:
  trap activation/deactivation: `__activate_cptr_traps*`, `__activate_traps_hfgxtr()`, `__activate_traps_common()`, `___activate_traps()`, matching deactivate paths;
  lazy FP/SVE: `kvm_hyp_handle_fpsimd()`, `fpsimd_lazy_switch_to_guest/host()`;
  sysreg/memory-fault helpers: `kvm_hyp_handle_sysreg()`, `kvm_hyp_handle_dabt_low()`, `__fixup_guest_exit()`;
  debug/trace buffer support, PMU user trap setup, MPAM, CNT{P,V}CT fast emulation.
- Dependencies/integration:
  central inline companion to assembly world switch; depends on almost every arm64 KVM subsystem: traps, timers, VGIC, PMU, SVE/FPSIMD, nested virtualization, pKVM, debug, MTE.
- Risks:
  extremely high coupling and feature combinatorics; bugs here become world-switch corruption or wrong trap exposure.
  special erratum/workaround paths (`TX2 TVM`, `Ampere AC03`, speculative AT, Cortex-A510 2077057) add maintenance risk.
- Study notes:
  separate into themes when reading: trap register programming, lazy FP ownership, fast-path emulation, then exit fixup.
