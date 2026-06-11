# Research: sources/bpf-next/arch/x86/kvm/vmx/vmx_ops.h

Source group: `group-000945-16707e0207b0`
Grouped report: `Docs/researches/groups/group-000945-16707e0207b0_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/vmx_ops.h`
Purpose: low-level VMX instruction and VMCS accessor layer. It wraps `vmread`, `vmwrite`, `vmclear`, `vmptrld`, `invvpid`, and `invept`, including error/fault handling, type checking for VMCS fields, and transparent eVMCS dispatch.

Important symbols/configuration:
- Error hooks: `vmread_error`, `vmwrite_error`, `vmclear_error`, `vmptrld_error`, `invvpid_error`, `invept_error`.
- VMCS field validators: `vmcs_check16/32/64/l()` use `BUILD_BUG_ON_MSG` against VMCS field encoding classes to catch width mismatches at compile time.
- `__vmcs_readl()`: inline asm implementation of `vmread`, with two variants depending on `CONFIG_CC_HAS_ASM_GOTO_OUTPUT`; both distinguish VMFail from machine fault and call `kvm_spurious_fault()` on the latter.
- Public accessors `vmcs_read16/32/64/l()` and `vmcs_write16/32/64/l()` dispatch to eVMCS helpers when `kvm_is_using_evmcs()` is true.
- `vmcs_clear_bits()` / `vmcs_set_bits()` provide read-modify-write helpers for non-64-bit fields.
- `vmcs_clear()` and `vmcs_load()` handle native VMCS transitions; `vmcs_load()` switches to `evmcs_load()` in Hyper-V enlightened mode.
- `__invvpid()` / `__invept()` build architectural operands and issue invalidation instructions.
- Higher-level invalidation helpers: `vpid_sync_*()` and `ept_sync_*()` choose narrower invalidation scopes only when CPU capabilities report support.

Dependencies/integration:
- Includes `asm/vmx.h` for instruction constants/feature checks, `vmx_onhyperv.h` for eVMCS dispatch, `vmcs.h`, and generic KVM x86 helpers.
- This header is the narrow waist between higher-level VMX logic and actual VMX instructions.

Risks:
- Inline asm error paths are delicate, especially the non-`asm goto output` trampoline path that manually preserves calling convention assumptions.
- eVMCS/native VMCS multiplexing is hidden in accessors; callers must still respect field width and semantics.
- `vmcs_set_bits`/`clear_bits` explicitly reject 64-bit fields; accidental misuse is compile-time only when field is constant.

Study notes:
- This is the best file for understanding operational semantics: accessors, error paths, and invalidation behavior are all explicit.
- The compile-time field-width checks are an important defensive pattern in this subsystem.
