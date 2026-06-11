# Research: sources/bpf-next/tools/perf/dlfilters/dlfilter-test-api-v0.c

Source group: `group-004446-da14f08ab823`
Grouped report: `Docs/researches/groups/group-004446-da14f08ab823_research.md`

## `sources/bpf-next/tools/perf/dlfilters/dlfilter-test-api-v0.c`
Purpose: test plugin for the original dlfilter C ABI by embedding a copied v0 header/API contract instead of including the live header.

Important symbols/configuration:
- Local copies of `struct perf_dlfilter_sample`, `perf_dlfilter_al`, and `perf_dlfilter_fns` model the old ABI.
- `start()` parses six `--dlarg` arguments and seeds `struct filter_data`.
- `check_sample`, `check_al`, `check_addr_al`, `check_address_al`, `check_attr`, `check_object_code` validate host-provided callbacks/data.
- `filter_event_early()` / `filter_event()` call `do_checks()` and exercise early filtering behavior.

Dependencies:
- `<linux/perf_event.h>` and `<linux/types.h>` only; avoids depending on current public header layout.
- Requires loader to populate global `perf_dlfilter_fns`.

Integration role:
- Regression/compatibility test artifact for old plugin ABI handling in perf.

Risks:
- Intentionally duplicates ABI structs; if the test’s expected old ABI is wrong, it can produce misleading failures.
- Assumes exact sample values from the surrounding test harness.

Study notes:
- Compare with the v2 file to see ABI evolution points.
