# Research: sources/babeltrace/tests/bindings/python/bt2/test_mip1.py

Source group: `group-000039-328eebae62e9`
Grouped report: `Docs/researches/groups/group-000039-328eebae62e9_research.md`

## `sources/babeltrace/tests/bindings/python/bt2/test_mip1.py`
- Purpose and role: MIP-1-specific field coverage using the `trace-ir-test` plugin’s `AllFields` source and a sink that captures the first event payload field; tests blob, bit-array, option, and variant field-class metadata and const field wrappers.
- Risks and study notes: this file depends on the external test plugin and on field/message lifetime behavior called out in the fixture comment; it is the visible contract for blob media types, static lengths, length-field locations, active bit-array flags, selector locations, and unnamed variant options.
