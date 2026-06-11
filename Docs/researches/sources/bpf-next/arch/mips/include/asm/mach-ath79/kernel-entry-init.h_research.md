# Research: sources/bpf-next/arch/mips/include/asm/mach-ath79/kernel-entry-init.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ath79/kernel-entry-init.h`
ATH79-specific early assembly setup for kernel entry. The `kernel_entry_setup` macro rewrites `CP0_CONFIG` coherency bits to switch KSEG0 from write-through/no-write-allocate to cacheable noncoherent write-back/write-allocate; `smp_slave_setup` is empty. Dependencies are CP0 register/constant names available to assembler, and the integration role is extremely early boot performance/sanity tuning. Risk/study note: it intentionally overrides bootloader state.
