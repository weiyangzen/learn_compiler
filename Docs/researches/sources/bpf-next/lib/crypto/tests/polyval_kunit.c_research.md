# Research: sources/bpf-next/lib/crypto/tests/polyval_kunit.c

Source group: `group-003965-48a4877fc571`
Grouped report: `Docs/researches/groups/group-003965-48a4877fc571_research.md`

## `sources/bpf-next/lib/crypto/tests/polyval_kunit.c`
- Purpose: POLYVAL KUnit suite with generic hash coverage, RFC example verification, key-preparation safety checks, and benchmark.
- Important symbols: `test_key`, `polyval_init_withtestkey()`, `polyval_withtestkey()`, template macro bindings, `test_polyval_rfc8452_testvec()`, all-ones/key consistency/guarded/alignment/IRQ tests, suite init/exit.
- Dependencies: `<crypto/gf128hash.h>`, vectors header, template header, IRQ test helper.
- Integration role: same adapter pattern as GHASH, but with an added RFC 8452 interoperability test for AES-GCM-SIV’s POLYVAL usage.
- Risks: prepared-key bytewise equality is asserted just like GHASH; comment notes only 8-byte alignment is required even if assembly prefers more, so any hidden stronger assumption would surface here.
- Study notes: the RFC vector is valuable because it checks externally standardized semantics rather than only internally generated vectors.
