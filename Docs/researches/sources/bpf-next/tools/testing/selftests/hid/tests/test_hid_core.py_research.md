# Research: sources/bpf-next/tools/testing/selftests/hid/tests/test_hid_core.py

Source group: `group-004618-28872b2874be`
Grouped report: `Docs/researches/groups/group-004618-28872b2874be_research.md`

## `sources/bpf-next/tools/testing/selftests/hid/tests/test_hid_core.py`
- Purpose: a targeted parser-stability test for `hid-core.c`, specifically collection-stack reallocation/overflow handling.
- Important symbols: `TestCollectionOverflow.create_device()` constructs one deeply nested mouse report descriptor with many repeated logical collections plus a feature/input tail; `test_rdesc()` intentionally contains no assertions.
- Dependencies: only `.base` and `logging` are used; the harness is `base.BaseTestCase.TestUhid`.
- Integration role: this is a crash/regression sentinel rather than a functional event test. The descriptor is fed to the kernel through the UHID test path to exercise parser internals.
- Risks: the test is explicitly negative-only: success means “no obvious crash,” not proof of correctness. If the parser bug becomes harder to trigger, this can pass silently. The descriptor itself is intentionally pathological and hard to maintain.
- Study notes: the comments point directly at the kernel change being guarded (“replace the collection tree pointers with indices”), so this file is best read as a minimized reproducer encoded as a selftest.
