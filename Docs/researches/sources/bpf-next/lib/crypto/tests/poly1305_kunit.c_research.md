# Research: sources/bpf-next/lib/crypto/tests/poly1305_kunit.c

Source group: `group-003965-48a4877fc571`
Grouped report: `Docs/researches/groups/group-003965-48a4877fc571_research.md`

## `sources/bpf-next/lib/crypto/tests/poly1305_kunit.c`
- Purpose: Poly1305 KUnit suite using the generic hash template plus Poly1305-specific arithmetic stress tests.
- Important symbols/config: local convenience `poly1305()` wrapper, `test_key`, template macro bindings, `poly1305_suite_init()/exit()`, `test_poly1305_allones_keys_and_message()`, `test_poly1305_reduction_edge_cases()`.
- Dependencies: `<crypto/poly1305.h>`, generated vectors header, template header.
- Integration role: adapts the stateful Poly1305 API to the template and adds checks for key clamping, final-addition carries, cumulative overflow, and near-modulus reductions.
- Risks: the wrapper copies `poly1305_desc_ctx` semantics into test code rather than using a dedicated library one-shot API; reduction-edge tests assume the documented modulo arithmetic and little-endian interpretation exactly.
- Study notes: the all-ones test keeps a long-running context and repeatedly snapshots/finalizes copies, which is stronger than isolated one-shot vectors for catching partial-reduction bugs.
