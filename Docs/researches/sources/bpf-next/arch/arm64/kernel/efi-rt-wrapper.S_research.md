# Research: sources/bpf-next/arch/arm64/kernel/efi-rt-wrapper.S

Source group: `group-000731-73a26e393be9`
Grouped report: `Docs/researches/groups/group-000731-73a26e393be9_research.md`

## `sources/bpf-next/arch/arm64/kernel/efi-rt-wrapper.S`
Purpose: assembly wrapper around EFI runtime calls that switches to a dedicated EFI runtime stack, preserves callee-saved state, and detects forbidden `x18` corruption.

Important symbols/configuration:
- Entry wrapper: `__efi_rt_asm_wrapper`.
- Recovery stub after firmware fault fixup: `__efi_rt_asm_recover`.
- `efi_rt_stack_top` and tail call to `efi_handle_corrupted_x18`.

Dependencies:
- Used by EFI runtime code in `efi.c`.
- Respects AAPCS/x18 platform-register contract; conditionally restores shadow call stack state under `CONFIG_SHADOW_CALL_STACK`.

Integration role:
- Hardens firmware calls against bad stack usage and x18 clobbering, while giving exception fixup code a known recovery point.

Risks:
- Assumes EFI runtime services take at most 5 arguments; valid today, but the wrapper is tightly ABI-coupled.
- Recovery path depends on the stack-frame layout and recorded task SP in the EFI runtime stack footer.

Study notes:
- The `x18` corruption handling is the key arm64-specific hardening detail.
- Compare with `efi_runtime_fixup_exception()` in `efi.c` to understand the recover path.
