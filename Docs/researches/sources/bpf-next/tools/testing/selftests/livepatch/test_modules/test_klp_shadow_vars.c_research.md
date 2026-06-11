# Research: sources/bpf-next/tools/testing/selftests/livepatch/test_modules/test_klp_shadow_vars.c

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/livepatch/test_modules/test_klp_shadow_vars.c`
- Purpose: in-kernel exerciser for the livepatch shadow variable API with detailed pointer-stable logging.
- Key symbols: pointer-ID mapping via `struct shadow_ptr` and `ptr_id()`; wrappers `shadow_get/alloc/get_or_alloc/free/free_all`; ctor/dtor helpers; six-pass test flow in `test_klp_shadow_vars_init()`.
- Dependencies: livepatch shadow APIs, list API, slab allocation.
- Integration role: generates the structured dmesg transcript consumed by `test-shadow-vars.sh`.
- Risks/study notes: heavy logging is the test oracle. The pointer-ID indirection is important because raw addresses would make golden-output comparison impossible.
