# Research: sources/bpf-next/arch/x86/include/asm/tdx.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/tdx.h`
- Intel TDX guest/host kernel interface. Defines software error encodings, `ve_info`, guest initialization/VE helpers, KVM hypercall entry, and host-side SEAMCALL wrappers plus TD/VP state structures and page/key helpers.
- Depends on shared TDX ABI, page tables, MCE, and CPU metadata; integration spans TDX guest exception handling and host TD lifecycle. Risks: strong config bifurcation (`CONFIG_INTEL_TDX_GUEST/HOST`), retry logic around entropy errors, and KeyID/physical-address composition via `boot_cpu_data.x86_phys_bits`.
