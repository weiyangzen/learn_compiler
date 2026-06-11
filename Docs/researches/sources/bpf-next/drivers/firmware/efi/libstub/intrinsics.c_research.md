# Research: sources/bpf-next/drivers/firmware/efi/libstub/intrinsics.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/intrinsics.c`
- Purpose: stub-local implementations/overrides for `memcpy`, `memmove`, `memset`, and `memcmp`.
- Important symbols/config: firmware-backed `memcpy`/`memset` call boot services `copy_mem`/`set_mem` while boot services are live; fall back to local routines after EBS.
- Dependencies: `efi_system_table`, boot-services presence, optional KASAN alias handling.
- Integration role: ensures the stub can keep using basic memory ops before and after boot-services exit without pulling libc-like runtime support.
- Risks/study notes: `memmove` is aliased to `memcpy`, which is safe only because the implementation intentionally behaves like memmove; behavior switches on `boottime == NULL`.
