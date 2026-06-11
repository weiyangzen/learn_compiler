# Research: sources/bpf-next/include/linux/ksm.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/ksm.h`
- Purpose: public interface for KSM (Kernel Samepage Merging), including process/VMA enrollment, zero-page accounting, migration/rmap helpers, and merge policy queries.
- Important symbols/config: `CONFIG_KSM` gates real behavior. Key exported APIs include `ksm_madvise()`, `ksm_vma_flags()`, merge-any enable/disable calls, `__ksm_enter/exit()`, `ksm_might_need_to_copy()`, `rmap_walk_ksm()`, `folio_migrate_ksm()`, and process stats helpers. `is_ksm_zero_pte()` uses the dirty bit to mark KSM-mapped zeropages.
- Integration role: MM code consults KSM during madvise, exec/fork/exit, swap fault handling, migration, and process management. Zero-page accounting is tracked both globally and per-mm.
- Risks/study notes: the dirty-bit reuse for KSM zeropage identification is a subtle semantic overload worth remembering. Disabled builds provide stubs, but some helpers only exist under `CONFIG_MMU` even when KSM is off, so compile-time behavior varies.
