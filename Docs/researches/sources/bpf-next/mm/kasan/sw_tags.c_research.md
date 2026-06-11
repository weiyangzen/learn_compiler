# Research: sources/bpf-next/mm/kasan/sw_tags.c

Source group: `group-004002-acc9844e4789`
Grouped report: `Docs/researches/groups/group-004002-acc9844e4789_research.md`

## `sources/bpf-next/mm/kasan/sw_tags.c`
- Purpose: core software tag-based KASAN runtime: tag generation, range checking, byte accessibility tests, compiler ABI hooks, and tag-mismatch escalation.
- Important symbols/config: per-CPU `prng_state`, `kasan_init_sw_tags()`, `kasan_random_tag()`, `kasan_check_range()`, `kasan_byte_accessible()`, exported `__hwasan_load/store*`, `__hwasan_tag_memory()`, `kasan_tag_mismatch()`.
- Dependencies: tag helpers and shadow access, shared reporting via `kasan_report()`, stack-collection initialization via `kasan_init_tags()`.
- Integration role: this is the enforcement side for software tag mode; compiler-inserted HWASan-style callbacks land here, then delegate to shared reporting on mismatch.
- Risks: tag RNG is intentionally weak/non-atomic; comments frame this as acceptable probabilistic detection, not hard security. `KASAN_TAG_KERNEL` accesses are exempt to avoid false positives from `kmap`-style pointer tag loss.
- Study notes: overflow is detected both by pointer wrap (`addr + size < addr`) and by per-granule shadow tag mismatch. The return contract is inverted around reporting: failed checks return `!kasan_report(...)`.
