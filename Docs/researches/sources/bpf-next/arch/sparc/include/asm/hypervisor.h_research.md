# Research: sources/bpf-next/arch/sparc/include/asm/hypervisor.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/hypervisor.h`
- Purpose: master sun4v hypervisor ABI header. It documents trap calling conventions, enumerates trap/function numbers and error codes, and exposes C prototypes for the kernel-side wrappers that issue those traps.
- Key symbols/config: `HV_FAST_TRAP`, hyper-fast trap numbers, `HV_E*` status codes, service IDs for CPU/MMU/PCI/LDC/TOD/console/perf/etc., and ABI-visible structs such as `hv_tsb_descr`, `hv_fault_status`, `hv_trap_trace_*`, `hv_mmu_statistics`, `hv_ncs_*`. Offset macros mirror struct layout, so this header doubles as a binary layout contract for C and assembly.
- Dependencies/integration: used by sun4v-specific low-level code, MMU context code, LDC, interrupt, PCI/IOMMU, perf, machine-description, and reboot/power paths. `__ASSEMBLER__` guards separate C structs/prototypes from assembly-visible constants.
- Risks/study notes: alignment/reserved-argument rules are pervasive and easy to violate; many APIs have partial-progress semantics (`RET1` length/count) and “must continue calling” behavior; comments define undefined behavior for invalid TTEs/permanent mappings; DAX/CCB flag macros rely on `BIT()`/`GENMASK()` from other includes, so include order matters.
