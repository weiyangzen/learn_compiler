# Research: sources/bpf-next/arch/arm64/kvm/hyp/include/hyp/adjust_pc.h

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/include/hyp/adjust_pc.h`
- Purpose: inline helpers for advancing guest/host PCs after emulation.
- Important symbols/config:
  `kvm_skip_instr()`, `__kvm_skip_instr()`, `kvm_skip_host_instr()`.
- Dependencies/integration:
  uses AArch32 helper `kvm_skip_instr32()` and clears BTYPE / single-step state for AArch64.
  `__kvm_skip_instr()` works while guest ELR/SPSR are live in hardware.
- Risks:
  wrong helper choice would desynchronize saved vs live state.
- Study notes:
  small header, but heavily reused by emulation and exception code.
