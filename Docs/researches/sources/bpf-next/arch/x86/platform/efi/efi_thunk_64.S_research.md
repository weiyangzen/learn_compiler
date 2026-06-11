# Research: sources/bpf-next/arch/x86/platform/efi/efi_thunk_64.S

Source group: `group-000952-ebec6a74344b`
Grouped report: `Docs/researches/groups/group-000952-ebec6a74344b_research.md`

## `sources/bpf-next/arch/x86/platform/efi/efi_thunk_64.S`
- Purpose: thunk from a 64-bit kernel into 32-bit EFI runtime services after `ExitBootServices()`.
- Important symbols: `__efi64_thunk`, return trampoline `__efi64_thunk_ret_tramp`, and global `efi_mixed_mode_stack_pa`.
- Dependencies/config: depends on a 1:1 mapped low stack, physical kernel-text alias calculations, and far returns between `__KERNEL32_CS` and `__KERNEL_CS`.
- Integration role: assembly half of mixed-mode runtime support used by `efi_64.c` thunk wrappers.
- Risks/study notes: correctness hinges on the identity mappings set up earlier; both code and stack addresses must be reachable by 32-bit firmware. The trampoline exists partly to satisfy objtool.
