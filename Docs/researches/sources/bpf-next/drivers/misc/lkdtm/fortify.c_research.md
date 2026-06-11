# Research: sources/bpf-next/drivers/misc/lkdtm/fortify.c

Source group: `group-002306-21150615134c`
Grouped report: `Docs/researches/groups/group-002306-21150615134c_research.md`

## `sources/bpf-next/drivers/misc/lkdtm/fortify.c`
- Purpose: runtime LKDTM tests for fortified string/memory helpers and object-size checking.
- Important symbols/config: test entrypoints `lkdtm_FORTIFY_STR_MEMBER`, `...MEM_OBJECT`, `...MEM_MEMBER`, `...STRSCPY`; global `fortify_scratch_space` prevents optimization; exported category `fortify_crashtypes`; expectations are tied to `CONFIG_FORTIFY_SOURCE`.
- Dependencies: `strscpy`, `memcpy`, `strlen`, `kmalloc/kstrdup`, and LKDTM reporting macros from `lkdtm.h`.
- Integration role: contributes the fortify category consumed by `core.c` and exposed as debugfs crash types.
- Risks: these tests intentionally rely on volatile sizes to bypass compile-time rejection and force runtime detection; if hardening is absent, they may silently corrupt stack/heap before printing failure diagnostics.
- Study notes: `FORTIFY_STRSCPY` also validates normal `strscpy()` semantics before attempting the overflow path; union case (`weird.src`) exercises object-size handling across subobjects.
