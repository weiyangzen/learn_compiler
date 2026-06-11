# Research: sources/bpf-next/crypto/jitterentropy-testing.c

Source group: `group-000972-f8757d00ae73`
Grouped report: `Docs/researches/groups/group-000972-f8757d00ae73_research.md`

## `sources/bpf-next/crypto/jitterentropy-testing.c`
- Purpose: debug/test interface for exposing raw high-resolution timing samples from the jitter RNG through `debugfs`.
- Important symbols: `struct jent_testing` is a ring buffer plus enable/boot-test state; `jent_testing_store()` accepts samples when runtime testing is enabled or boot sampling is active; `jent_testing_extract_user()` batches up to 125 `u64` samples per copy-to-user cycle; `jent_raw_hires_entropy_store()` is the exported producer hook used by timing collection.
- Dependencies/integration: depends on `debugfs`, wait queues, spinlocks, atomics, and `jitterentropy.h`. The boot-time behavior is controlled by module parameter `boot_raw_hires_test`.
- Risks/study notes: this is instrumentation, not entropy generation. Concurrency and state transitions matter more than crypto: boot-mode collection disables itself once the ring buffer is filled, and runtime collection can be toggled indirectly through read paths.
