# Research: sources/bpf-next/arch/x86/include/asm/uv/uv.h

Source group: `group-000918-7af2c9107a6f`
Grouped report: `Docs/researches/groups/group-000918-7af2c9107a6f_research.md`

## `sources/bpf-next/arch/x86/include/asm/uv/uv.h`
Purpose: top-level UV platform presence/type helpers.

Important symbols/configuration: defines `enum uv_system_type { UV_NONE, UV_LEGACY_APIC, UV_X2APIC }`. Under `CONFIG_X86_UV`, exposes `uv_systab_phys`, `get_uv_system_type()`, `is_early_uv_system()`, `is_uv_system()`, `is_uv_hubbed()`, and init hooks; otherwise provides stubs.

Dependencies/integration: depends on EFI for early-system-table detection. This header is the feature gate other UV code can cheaply include.

Risks/study notes: the helper `uv(int uvtype)` returns a bitmask and treats `0` as “any”, so it is a utility convention rather than a pure predicate. Non-UV builds compile away the entire platform.
