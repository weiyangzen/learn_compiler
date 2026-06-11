# Research: sources/bpf-next/tools/testing/selftests/kvm/include/arm64/processor.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/arm64/processor.h`
- Purpose: core arm64 selftest header for KVM register IDs, MAIR/TCR/PTE encodings, exception-vector numbering, descriptor-table setup hooks, MMIO/barrier helpers, SMCCC call prototypes, and EL2-aware register aliasing via `ctxt_reg_alias()`.
- Dependencies/integration: layers on `kvm_util.h`, `ucall_common.h`, and kernel `asm/*` sysreg definitions; guest code uses the inline asm helpers (`isb/dsb/dmb`, `readl/writel`, IRQ masking), while host tests use the vCPU/vm setup APIs. Risks/study: `ctxt_reg_alias()` requires a compile-time constant and `BUILD_BUG()`s on unknown encodings; page-table/address-mask macros encode LPA2/LPA assumptions and must track KVM/kernel ABI.
