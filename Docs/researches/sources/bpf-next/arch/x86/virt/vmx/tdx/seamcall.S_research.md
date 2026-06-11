# Research: sources/bpf-next/arch/x86/virt/vmx/tdx/seamcall.S

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/virt/vmx/tdx/seamcall.S`
Purpose: host-side assembly wrappers for invoking SEAM software (P-SEAMLDR / TDX module) with various register-save conventions. Important symbols: `__seamcall`, `__seamcall_ret`, `__seamcall_saved_ret`, `TDX_MODULE_CALL`. Dependencies: included `tdxcall.S` macro implementation, x86 calling convention, `.noinstr.text` for non-instrumentable path. Integration role: lowest-level TDX host ABI bridge used by higher-level TDX/KVM code. Risks/study notes: register contract is the interface; `__seamcall_saved_ret` lives in no-instrumentation text because KVM requires it for TD entry paths.
