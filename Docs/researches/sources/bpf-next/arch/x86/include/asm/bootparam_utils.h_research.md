# Research: sources/bpf-next/arch/x86/include/asm/bootparam_utils.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/bootparam_utils.h`
- Purpose: sanitizes `boot_params` from buggy bootloaders that leave unknown fields uninitialized.
- Important symbols: `BOOT_PARAM_PRESERVE`, `struct boot_params_to_save`, `sanitize_boot_params()`.
- Dependencies/integration: relies on `struct boot_params` layout and C library helpers (`memset`, `memcpy`, `offsetof`, `ARRAY_SIZE`) being available in inclusion context.
- Risks/study notes: only runs when `boot_params->sentinel` is set; preserve-list is explicit and conservative, so missing fields would be zeroed. The comment makes boot-spec compliance intent very clear.
