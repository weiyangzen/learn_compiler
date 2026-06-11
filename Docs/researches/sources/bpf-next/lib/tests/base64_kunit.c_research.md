# Research: sources/bpf-next/lib/tests/base64_kunit.c

Source group: `group-003985-dd3ddbb1e1b3`
Grouped report: `Docs/researches/groups/group-003985-dd3ddbb1e1b3_research.md`

## `sources/bpf-next/lib/tests/base64_kunit.c`
- Purpose: KUnit coverage for `base64_encode()`/`base64_decode()` including correctness, variant handling, and lightweight benchmarking.
- Important symbols/config: helpers `expect_encode_ok()`, `expect_decode_ok()`, `expect_decode_err()` centralize assertions; `base64_performance_tests()` logs per-run nanoseconds using `ktime_get_ns()` and `kunit_info()`. Variants exercised are `BASE64_STD`, `BASE64_URLSAFE`, and `BASE64_IMAP`.
- Dependencies: `<linux/base64.h>`, KUnit, heap allocation (`kmalloc/kfree`), and random input generation via `get_random_bytes()`.
- Integration role: validates canonical RFC-style examples, padding/no-padding behavior, invalid input rejection, and variant-specific alphabet substitutions.
- Risks: the performance test is informational, not stable benchmarking; fixed-size stack buffers in helper tests assume small vectors; error contract is hard-coded as `-1`.
- Study notes: the variant test is the clearest quick read because it shows exactly how STD output is transformed into URL-safe and IMAP alphabets before round-tripping through decode.
