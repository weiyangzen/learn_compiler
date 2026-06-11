# Research: sources/bpf-next/arch/powerpc/kernel/crash_dump.c

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/crash_dump.c`
- Purpose: PowerPC kdump/crashdump support, including low-memory trampoline setup and old-memory copying.
- Important symbols: `reserve_kdump_trampoline()`, `setup_kdump_trampoline()`, `create_trampoline()`, `copy_oldmem_page()`, `is_kdump_kernel()`, and RTAS-aware `crash_free_reserved_phys_range()`.
- Dependencies: memblock reservation, text patching helpers (`patch_instruction`, `patch_branch`), physical/virtual translation, `ioremap_cache()`, fadump state, and pSeries FWNMI symbols under `CONFIG_PPC_PSERIES`.
- Integration role: prepares tiny branch trampolines in reserved low memory so the crash kernel can reach the real kernel text window, and exposes crash-memory copying to generic dump readers.
- Risks/study notes: trampoline logic relies on PowerPC branch range limits and exact 8-byte layout; `copy_oldmem_page()` treats RAM and non-RAM differently, so stale memory-map assumptions would corrupt dump reads.
