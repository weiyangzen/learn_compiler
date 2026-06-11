# Research: sources/bpf-next/lib/math/tests/int_log_kunit.c

Source group: `group-003978-c094cf751f66`
Grouped report: `Docs/researches/groups/group-003978-c094cf751f66_research.md`

## `sources/bpf-next/lib/math/tests/int_log_kunit.c`
- Purpose: KUnit coverage for `intlog2()` and `intlog10()`.
- Important symbols/configuration: separate parameter tables include `0` and document that expected values include approximation error.
- Dependencies: KUnit and `<linux/int_log.h>`.
- Integration role: locks in current fixed-point outputs, including warning-triggering zero-input behavior returning `0`.
- Risks/study notes: these tests validate numerical output constants, so table changes or interpolation tweaks will require synchronized expectation updates.
