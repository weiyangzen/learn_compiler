# Research: sources/bpf-next/arch/arm64/kvm/hyp/exception.c

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/exception.c`
- Purpose: architectural exception injection/emulated exception entry for guest contexts, both AArch64 and AArch32.
- Important symbols/config:
  `enter_exception64()`, `get_except32_cpsr()`, `enter_exception32()`, `kvm_inject_exception()`, `__kvm_adjust_pc()`.
- Dependencies/integration:
  invoked after emulation/exception-pending flags are set; updates guest PC/PSTATE, ELR/SPSR, and AArch32 banked state.
  uses `hyp/adjust_pc.h`, nested flags, and live/sysreg-aware accessor wrappers.
- Risks:
  exception-entry rules depend on many architectural bits (`PAN`, `SSBS`, `DIT`, `TCO`, vector offsets, AArch32 return offsets). A single mismatch would produce architecturally wrong guest state.
- Study notes:
  `__kvm_adjust_pc()` is the key bridge: either inject pending exception or increment PC after successful emulation.
