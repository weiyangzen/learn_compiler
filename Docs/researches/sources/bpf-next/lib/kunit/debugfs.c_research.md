# Research: sources/bpf-next/lib/kunit/debugfs.c

Source group: `group-003975-9a06bab82bd1`
Grouped report: `Docs/researches/groups/group-003975-9a06bab82bd1_research.md`

## `sources/bpf-next/lib/kunit/debugfs.c`
- Purpose: expose per-suite KUnit results and rerun controls under debugfs.
- Important symbols/config: root dir `kunit`, per-suite files `results` and optionally `run`; `CONFIG_KUNIT_DEBUGFS` gates inclusion via header stubs.
- Dependencies: debugfs, seq_file, KUnit suite/test logging, string-stream fragments.
- Integration role: post-run inspection path and manual rerun mechanism for non-init suites.
- Risks: rerun path calls `__kunit_test_suites_init()` directly on write; logs are allocated once per suite and reused, so lifetime/order matters. If any test-case log allocation fails, all created logs are torn down.
- Study notes: `results` output is reconstructed as valid KTAP, including suite header lines not stored in the test logs themselves.
