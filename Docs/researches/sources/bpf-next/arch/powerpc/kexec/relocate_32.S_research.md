# Research: sources/bpf-next/arch/powerpc/kexec/relocate_32.S

Source group: `group-000827-210c00e4079b`
Grouped report: `Docs/researches/groups/group-000827-210c00e4079b_research.md`

## `sources/bpf-next/arch/powerpc/kexec/relocate_32.S`
- Purpose: Low-level 32-bit PowerPC relocation/copy trampoline used during kexec final jump.
- Important symbols/config:
  - Entry point `relocate_new_kernel`; size exported by `relocate_new_kernel_size`.
  - Platform-specific MMU handling:
    - `CONFIG_PPC_85xx`: uses `85xx_entry_mapping.S`.
    - `CONFIG_44x` / `CONFIG_PPC_47x`: elaborate temporary TLB remap flow because MMU cannot simply be disabled.
    - Fallback path: switches off translation via `SRR0/SRR1` + `rfi`.
  - Common copy loop walks the kexec indirection list, copies source pages to destination pages, XORs a checksum, flushes dcache/icache (`dcbst`, `icbi`), then branches to the new entry point.
- Dependencies/integration:
  - Consumes the same kexec page-list encoding (`IND_*` flags) as C-side loaders.
  - Assembly ABI expects `r3=page_list`, `r4=reboot_code_buffer`, `r5=start_address`.
- Risks:
  - Extremely architecture-specific TLB/MSR sequencing; small changes can brick the handoff.
  - The copy loop assumes page-aligned encoded entries and a valid indirection list.
- Study notes:
  - Treat this as platform bring-up code, not generic relocation logic.
  - The 44x/47x comments are valuable; the temporary mapping strategy is the main thing to understand.
