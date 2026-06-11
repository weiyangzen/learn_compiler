# Research: sources/bpf-next/arch/x86/virt/vmx/tdx/tdx.h

Source group: `group-000955-3f019cfa9839`
Grouped report: `Docs/researches/groups/group-000955-3f019cfa9839_research.md`

## `sources/bpf-next/arch/x86/virt/vmx/tdx/tdx.h`
- Purpose: shared architectural definitions for the host-side TDX implementation: SEAMCALL leaf numbers, page-type encodings, TDMR layout, and a few Linux-owned helper structs.
- Important symbols: `TDH_*`/`TDH_SYS_*` leaf IDs, `TDX_VERSION_SHIFT` for versioned leaves, page types `PT_NDA`/`PT_RSVD`, feature bit `TDX_FEATURES0_NO_RBP_MOD`, alignment rules `TDMR_INFO_ALIGNMENT` and `TDMR_INFO_PA_ARRAY_ALIGNMENT`.
- Data structures: `struct tdmr_reserved_area` and packed/aligned `struct tdmr_info` model the hardware ABI buffer passed to the module; `DECLARE_FLEX_ARRAY(reserved_areas)` means the runtime size depends on metadata. Linux-side tracking uses `struct tdx_memblock` and `struct tdmr_info_list`.
- Dependencies/integration: included by `tdx.c` and assembly/call wrappers; ABI correctness matters because these structures are handed to the module by physical address.
- Risks: packed/aligned hardware structs are brittle; any field/order/alignment mismatch breaks the TDX ABI. `tdmr_info_list` stores byte sizes as `int`, so consumers must keep multiplication/offset logic in sync with metadata limits.
- Study notes: the file intentionally separates “architecture-defined” content from Linux-owned helpers; that split is useful when tracing what is firmware ABI versus kernel bookkeeping.
