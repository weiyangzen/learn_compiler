# Research: sources/bpf-next/arch/x86/platform/uv/bios_uv.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/uv/bios_uv.c`
Wrapper layer around the UV EFI systab runtime callback, exporting many UV BIOS operations (SN info, watchlists, memprotect, VGA targeting, geo/topology queries). Key symbols are `uv_systab_phys`, `uv_systab`, `uv_bios_call*()`, and `uv_bios_init()`; dependencies include EFI runtime locking and UV systab layout/signature validation. Risk centers on runtime-firmware call availability and revision-dependent systab sizing/remapping.
