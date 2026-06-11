# Research: sources/bpf-next/arch/x86/kvm/vmx/tdx_arch.h

Source group: `group-000943-746cf84549c4`
Grouped report: `Docs/researches/groups/group-000943-746cf84549c4_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/tdx_arch.h`
- Purpose: architectural constants and packed layout definitions for TDX field encodings, TD params, and SEPT metadata.
- Important symbols: field builders `BUILD_TDX_FIELD*`, class IDs, `TDCS_EXEC()`, `TDVPS_VMCS()`, `TDVPS_STATE_NON_ARCH()`, `struct td_params`, GPAW/config flags, TSC conversion macros, SEPT state helpers, and metadata field IDs such as `TD_MD_FIELD_ID_CPUID_VALUES`.
- Dependencies/config: pure architectural definition header; relies only on basic Linux types/macros.
- Integration role: shared encoding layer between KVM and the TDX module ABI. `tdx.c` uses it to build SEAMCALL operands and packed initialization structures.
- Risks: packed/aligned layout and bit encodings are ABI-sensitive; changes here would directly affect SEAMCALL correctness.
- Study notes: `struct td_params` and the GPAW/TSC macros are the most important pieces for understanding VM init and CPUID setup.
