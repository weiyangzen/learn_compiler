# Research: sources/bpf-next/lib/crypto/tests/hash-test-template.h

Source group: `group-003965-48a4877fc571`
Grouped report: `Docs/researches/groups/group-003965-48a4877fc571_research.md`

## `sources/bpf-next/lib/crypto/tests/hash-test-template.h`
- Purpose: reusable KUnit test harness for hash and HMAC implementations, including vector checks, overlap/overrun checks, interrupt-context tests, and benchmarking.
- Important symbols/config: `TEST_BUF_LEN=16384`, guarded `test_buf`, deterministic LCG (`rand32`, `rand_bytes_seeded_from_len`), `hash_suite_init()/exit()`, `UNKEYED_HASH_KUNIT_CASES`, optional `HMAC` block, `benchmark_hash()`.
- Dependencies: KUnit, IRQ-context helper, `vmalloc/vfree`, caller-provided `HASH_*` and optional `HMAC_*` macros, caller-provided vector arrays/constants.
- Integration role: centralizes almost all common test behavior across MD5/SHA*/GHASH/POLYVAL/Poly1305-style suites.
- Risks: correctness of many suites depends on macro contracts being exact; the header defines static globals/functions, so it is intended for one inclusion per translation unit, not normal library reuse.
- Study notes: the guarded buffer design is deliberate ABI/tooling coverage for assembly implementations; the interrupt tests also exercise mixed task/softirq/hardirq incremental update safety.
