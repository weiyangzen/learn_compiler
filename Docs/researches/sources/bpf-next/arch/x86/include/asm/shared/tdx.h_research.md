# Research: sources/bpf-next/arch/x86/include/asm/shared/tdx.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/shared/tdx.h`
- Shared Intel TDX ABI/constants for guest and host: TDCALL/TDVMCALL leaf IDs, TD attributes, metadata field IDs, register exposure masks, page-size enums, and `tdx_module_args`.
- Integration spans both kernel guest support and host module interactions. Risks: ABI/bitfield stability is critical, and `_tdx_hypercall()` / `hcall_func()` encode conventions that higher layers must honor exactly.
