# Research: sources/bpf-next/arch/x86/Kconfig.debug

Source group: `group-000900-30d3b435827e`
Grouped report: `Docs/researches/groups/group-000900-30d3b435827e_research.md`

## `sources/bpf-next/arch/x86/Kconfig.debug`
- Purpose: x86-specific debugging and diagnostics Kconfig for early console, TLB/IOMMU debugging, instruction decoder selftests, entry-path checks, unwinders, and port-I/O delay behavior.
- Important symbols/configuration: `EARLY_PRINTK`, `EARLY_PRINTK_DBGP`, `EARLY_PRINTK_USB_XDBC`, `EFI_PGT_DUMP`, `DEBUG_TLBFLUSH`, `IOMMU_DEBUG`, `X86_DECODER_SELFTEST`, `DEBUG_ENTRY`, `X86_DEBUG_FPU`; unwinder choice among `UNWINDER_ORC`, `UNWINDER_FRAME_POINTER`, `UNWINDER_GUESS`.
- Dependencies/integration: depends on broader x86 config like `EFI`, `GART_IOMMU`, `INSTRUCTION_DECODER`, `X86_LOCAL_APIC`, `DEBUG_KERNEL`; `UNWINDER_ORC` selects `OBJTOOL`, directly affecting arch build behavior in `arch/x86/Makefile`.
- Integration role: gates extra boot/debug features used by early boot and postmortem tooling, and chooses the stack unwinder strategy used across crashes, perf, lockdep, livepatch, and `/proc/*/stack`.
- Risks: many options add runtime overhead or unsafe production behavior (`EARLY_PRINTK*`, `IOMMU_DEBUG`, `CPA_DEBUG`, `DEBUG_ENTRY`); the unwinder choice changes reliability/performance/memory usage materially.
- Study notes: `X86_DECODER_SELFTEST` is consumed in `arch/x86/Makefile` to run `arch/x86/tools posttest` during `bzImage` build; unwinder selection also influences generated headers and ORC hash generation.
