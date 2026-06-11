# Research: sources/bpf-next/arch/x86/include/asm/uaccess_64.h

Source group: `group-000918-7af2c9107a6f`
Grouped report: `Docs/researches/groups/group-000918-7af2c9107a6f_research.md`

## `sources/bpf-next/arch/x86/include/asm/uaccess_64.h`
Purpose: 64-bit backing for user-address validation, bulk user copies, nontemporal copy paths, optional address-tag masking, and clear-user.

Important symbols/configuration: `USER_PTR_MAX` and `valid_user_address()` define the top user address; `CONFIG_ADDRESS_MASKING` adds `untagged_addr()` and remote variants. `__access_ok()` has a small-constant fast path. `copy_user_generic()` uses `rep movsb` or `rep_movs_alternative` based on `X86_FEATURE_FSRM`; `__clear_user()` similarly selects `rep stosb` vs `rep_stos_alternative` via `X86_FEATURE_FSRS`.

Dependencies/integration: depends on alternatives patching, per-CPU state (`tlbstate_untag_mask`), runtime constants, KASAN, and SMAP. This header is the 64-bit data-plane behind the generic uaccess macros.

Risks/study notes: address-tag support is architecture-specific and easy to misunderstand; some paths tolerate tagged pointers, others explicitly mask them. `masked_user_access_begin()` avoids fencing by clamping the pointer, which is a different safety model than ordinary `access_ok()`. Copy helpers return remaining bytes, not copied bytes.
