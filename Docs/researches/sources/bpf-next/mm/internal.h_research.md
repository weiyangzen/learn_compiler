# Research: sources/bpf-next/mm/internal.h

Source group: `group-004001-f75fb43793fc`
Grouped report: `Docs/researches/groups/group-004001-f75fb43793fc_research.md`

## `sources/bpf-next/mm/internal.h`
Large internal MM header exposing cross-file helpers, inline policies, constants, and forward declarations used throughout `mm/`. It spans VMA/anon_vma helpers, PTE batching, reclaim/allocation internals, sparsemem, compaction, hwpoison hooks, vmalloc, KASAN-adjacent helpers, and many config-gated declarations.

Important items in this subset include `pmd_install()`, page-buddy helpers, `prep/init_compound_tail()`, hwpoison registration prototypes, vmalloc mapping helpers, `get_order_from_str()`, `gup_must_unshare()`, and the many config-driven static inlines that collapse features to no-ops. Dependencies are broad by design; this header is the glue layer for mm implementation files.

Integration role is infrastructural rather than algorithmic. Risks are maintainability and hidden coupling: behavior changes significantly with config, many helpers assume exact locking or page state preconditions, and misuse can silently break MM invariants. Study note: for this work item, it is most useful as the declaration source behind HVO, hwpoison injection, ioremap/vmalloc, and KASAN/quarantine helpers.
