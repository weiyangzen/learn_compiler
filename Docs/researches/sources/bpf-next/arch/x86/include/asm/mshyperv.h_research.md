# Research: sources/bpf-next/arch/x86/include/asm/mshyperv.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/mshyperv.h`
- Purpose: x86 Hyper-V guest/root interface: hypercall wrappers, MMU/TLB hooks, MSI mapping, isolation mode helpers, VTL support, and assist-page accessors.
- Key symbols/config: `HV_IOAPIC_BASE_ADDRESS`, VTL constants, static keys `isolation_type_snp/tdx`, hypercall backends `hv_*_hypercall`, `hv_do_hypercall`, fast hypercalls, `hv_get_vp_assist_page`, TLB flush APIs, MSI mapping helpers, GHCB/SNP helpers, `mshv_vtl_cpu_context`.
- Dependencies/integration: tied to `CONFIG_HYPERV`, `CONFIG_AMD_MEM_ENCRYPT`, `CONFIG_INTEL_TDX_GUEST`, Hyper-V MSR/ABI headers, static calls, Hyper-V interrupt routing, and confidential-VM support.
- Risks: hypercall ABI is sensitive to 32/64-bit register marshaling; many helpers silently stub or return errors when Hyper-V is off; isolation backends alter semantics significantly.
- Study notes: most relevant pieces are hypercall dispatch (`hv_do_hypercall*`) and the config-gated backend split between standard, SNP, and TDX paths.
