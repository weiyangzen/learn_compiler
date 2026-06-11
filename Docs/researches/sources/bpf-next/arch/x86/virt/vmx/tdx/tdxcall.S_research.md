# Research: sources/bpf-next/arch/x86/virt/vmx/tdx/tdxcall.S

Source group: `group-000955-3f019cfa9839`
Grouped report: `Docs/researches/groups/group-000955-3f019cfa9839_research.md`

## `sources/bpf-next/arch/x86/virt/vmx/tdx/tdxcall.S`
- Purpose: low-level assembly helper for TDCALL/SEAMCALL entry/exit, register marshaling, fault conversion, and optional output capture.
- Important symbols: instruction encodings `tdcall`/`seamcall`; macro `TDX_MODULE_CALL host:req ret=0 saved=0` parameterizes host vs guest, whether outputs are copied back, and whether callee-saved/shared registers are handled.
- ABI handling: leaf number is passed in `%rdi` and moved to `%rax`; a `struct tdx_module_args` at `%rsi` supplies/receives register arguments. When `saved=1`, the macro preserves ABI-mandated callee-saved registers and handles leaves like `VP.ENTER` that may clobber almost everything.
- Fault/error handling: host SEAMCALL path converts `VMfailInvalid` into `TDX_SEAMCALL_VMFAILINVALID`, and #GP/#UD traps into software-class TDX errors via `TDX_SW_ERROR`. Extable routing uses `_ASM_EXTABLE_FAULT`.
- Security/integration: after return from shared-register leaves, it zeroes a broad register set to avoid speculative use of guest/VMM values. This is the core plumbing behind the C wrappers used by `tdx.c`.
- Risks: this code is extremely ABI-sensitive; stack layout and save/restore ordering must match both x86-64 calling convention and TDX leaf semantics. Mis-tagging `saved`/`ret` for a leaf would silently corrupt outputs or state.
