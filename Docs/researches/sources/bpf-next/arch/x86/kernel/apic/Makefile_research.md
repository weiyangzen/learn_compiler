# Research: sources/bpf-next/arch/x86/kernel/apic/Makefile

Source group: `group-000921-b97e6d183cc2`
Grouped report: `Docs/researches/groups/group-000921-b97e6d183cc2_research.md`

## `sources/bpf-next/arch/x86/kernel/apic/Makefile`
- Purpose: build manifest for x86 APIC/IO-APIC objects, with ordering constraints that affect runtime probe selection.
- Important symbols/config: `KCOV_INSTRUMENT := n`; object selection by `CONFIG_X86_LOCAL_APIC`, `CONFIG_X86_IO_APIC`, `CONFIG_PCI_MSI`, `CONFIG_SMP`, `CONFIG_X86_64`, `CONFIG_X86_X2APIC`, `CONFIG_X86_NUMACHIP`, `CONFIG_X86_UV`, `CONFIG_AMD_SECURE_AVIC`.
- Dependencies: Kbuild config symbols; probe ordering is encoded by object list order.
- Integration role: determines which APIC implementations get built and, on x86_64, which probe backends are tried first; also ensures `probe_$(BITS).o` ordering for 32-bit/64-bit behavior.
- Risks: comments explicitly note listing order matters for APIC probing, so reordering object lines can change runtime behavior without source-level logic changes.
- Study notes: this is a good reminder that some x86 APIC selection logic is build-order-sensitive, not just feature-flag-sensitive.
