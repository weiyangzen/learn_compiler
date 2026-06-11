# Research: sources/bpf-next/arch/arm64/include/asm/uaccess.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/asm/uaccess.h`
Purpose: arm64 user-memory access primitives, PAN/TTBR0 toggling, masked user pointers, inline `get_user`/`put_user`, bulk copy/clear hooks, and MTE-aware nofault helpers.

Important symbols/configuration: `access_ok()`, `uaccess_ttbr0_enable/disable()`, `uaccess_enable_privileged()/disable_privileged()`, `uaccess_mask_ptr()`, `__raw_get_user`, `__raw_put_user`, `raw_copy_{from,to}_user`, `user_access_begin/end`, `clear_user`; behavior is split heavily by `CONFIG_ARM64_SW_TTBR0_PAN`, `CONFIG_ARM64_TAGGED_ADDR_ABI`, MTE support, and asm-goto support.

Dependencies/integration: ties together exception-table fixups, sysreg access, thread flags, `current_thread_info()->ttbr0`, MTE tag control, KASAN checks, and arch copy routines supplied elsewhere. This header is on the hot path for syscalls, faults, compat handling, and emulation code.

Risks/study notes: correctness depends on never sleeping between TTBR0 enable/disable windows; macros explicitly pre-evaluate expressions to avoid that. Pointer masking clears bit 55 to block TTBR1/kernel reachability, so any change in VA layout assumptions is sensitive. Exception-table annotations are central: faults become `-EFAULT` or zero-filled loads rather than crashes.
