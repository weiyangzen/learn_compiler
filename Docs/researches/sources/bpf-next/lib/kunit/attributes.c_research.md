# Research: sources/bpf-next/lib/kunit/attributes.c

Source group: `group-003975-9a06bab82bd1`
Grouped report: `Docs/researches/groups/group-003975-9a06bab82bd1_research.md`

## `sources/bpf-next/lib/kunit/attributes.c`
- Purpose: attribute metadata/filtering/printing support for KUnit suites and cases.
- Important symbols/config: internal `struct kunit_attr` table currently covers `speed`, `module`, and `is_init`; filtering parses operators from `op_list`; exported helpers include `kunit_print_attr`, `kunit_get_filter_count`, `kunit_next_attr_filter`, `kunit_filter_attr_tests`.
- Dependencies: KUnit suite/case structures and logging.
- Integration role: backs executor-side attribute filtering and optional attribute listing.
- Risks: values are passed as `void *`-encoded scalars, so type discipline is manual. Filter parsing mutates the input string in place and reports errors via both return value and `*err`.
- Study notes: unset test attributes fall back to suite attributes, then to per-attribute defaults during filtering.
