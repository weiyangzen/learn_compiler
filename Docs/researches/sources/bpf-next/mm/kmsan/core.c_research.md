# Research: sources/bpf-next/mm/kmsan/core.c

Source group: `group-004003-9c21f5614898`
Grouped report: `Docs/researches/groups/group-004003-9c21f5614898_research.md`

## `sources/bpf-next/mm/kmsan/core.c`
Purpose: core KMSAN metadata operations for poisoning/unpoisoning memory, stack-origin capture, metadata-aware memmove semantics, and uninitialized memory checking.

Important symbols/configuration:
- `bool kmsan_enabled` is the global runtime gate.
- `DEFINE_PER_CPU(struct kmsan_ctx, kmsan_percpu_ctx)`: interrupt/NMI-safe context fallback when `current->kmsan_ctx` is unavailable.
- `kmsan_internal_poison_memory()` and `kmsan_internal_unpoison_memory()` are the primitive state setters.
- `kmsan_save_stack_with_flags()` and `kmsan_internal_chain_origin()` implement origin capture and origin-chain compression/depth limiting.
- `kmsan_internal_memmove_metadata()` copies shadow bytewise and rewrites origins carefully for overlap and alignment cases.
- `kmsan_internal_set_shadow_origin()` updates shadow/origin ranges in lockstep.
- `kmsan_internal_check_memory()` walks shadow/origin data across page boundaries and reports contiguous poisoned runs.
- `kmsan_metadata_is_contiguous()` validates that a range maps to consistent metadata pages before bulk operations.

Dependencies:
- Stack depot/stacktrace for origins, page/vmalloc translation, KMSAN metadata helpers from `kmsan.h`, and low-level `__memset`.
- Reporting path depends on `kmsan_report()`.

Integration role:
- Provides the backend used by hooks and compiler instrumentation.
- Encodes the main semantic model: shadow bytes indicate initializedness; origin slots identify where poisoned data came from; chained origins capture store history.

Risks:
- `kmsan_internal_memmove_metadata()` is alignment-sensitive and easy to get wrong; it is responsible for preserving correct origin propagation on overlapping copies.
- `kmsan_metadata_is_contiguous()` is a defensive guard; violations mean the runtime is about to cross incompatible metadata mappings.
- Origin chaining intentionally truncates at `KMSAN_MAX_ORIGIN_DEPTH`; reports may be incomplete for long copy/store chains.
- `kmsan_vmalloc_to_page_or_null()` assumes vmalloc/module classification and valid PFNs.

Study notes:
- Compare `kmsan_internal_memmove_metadata()` with `kmsan_test.c` cases covering aligned/unaligned copies and initialized gaps.
- The “checked” flag in set/unpoison APIs controls whether missing metadata is a hard warning or a tolerated case.
- `kmsan_internal_check_memory()` reports per-origin runs, not merely first poisoned byte.
