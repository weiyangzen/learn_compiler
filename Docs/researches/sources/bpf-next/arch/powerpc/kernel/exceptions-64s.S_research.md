# Research: sources/bpf-next/arch/powerpc/kernel/exceptions-64s.S

Source group: `group-000819-b0a3fb2b2482`
Grouped report: `Docs/researches/groups/group-000819-b0a3fb2b2482_research.md`

## `sources/bpf-next/arch/powerpc/kernel/exceptions-64s.S`
- Purpose: the main 64-bit Book3S server exception subsystem, covering real/virtual fixed vectors, syscall/SCV entry, KVM guest interception, soft-masked interrupt replay, machine-check/NMI paths, and several security-mitigation trampolines.
- Important symbols: fixed-section layout macros (`EXC_REAL_BEGIN`, `EXC_VIRT_BEGIN`, `TRAMP_*`), interrupt-definition machinery (`INT_DEFINE_*`, `GEN_INT_ENTRY`, `GEN_COMMON`), `KVMTEST`, `MASKED_INTERRUPT`, `system_call_vectored`, `system_reset_common`, `machine_check_early_common`, `hardware_interrupt_common`, plus flush/mitigation trampolines like `entry_flush_fallback`, `rfi_flush_fallback`, `rfscv_flush_fallback`.
- Configuration/dependencies: deeply tied to PACA state, KUAP/KUEP-like protection helpers, MMU mode feature sections (hash vs radix), KVM Book3S, relocatable-kernel constraints, POWER-specific facilities (CFAR, PPR, TM, HSRR, HMI, HV doorbells), and many C handlers.
- Integration role: defines the ABI-critical entry/exit contract for almost all 64-bit Book3S traps and interrupts, including dual real/virt vector copies and special host-vs-guest routing.
- Risks: placement and reachability constraints are explicit and strict; early-boot endian fixup is extremely delicate; many paths save fewer registers for performance, so correctness depends on async/sync distinction; soft-mask replay and PACA `*_VALID` bookkeeping must match exact SRR/HSRR return paths; speculation/L1D flush fallback code is security-sensitive and stateful.
- Study notes: `scv` is treated specially and marked as soft-masked text; system reset and machine check have bespoke emergency-stack/real-mode handling; async interrupts often skip CFAR/NVGPR save for speed, while KVM/HV-capable variants selectively retain more state.
