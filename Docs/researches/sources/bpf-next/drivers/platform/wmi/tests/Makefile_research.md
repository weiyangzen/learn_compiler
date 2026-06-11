# Research: sources/bpf-next/drivers/platform/wmi/tests/Makefile

Source group: `group-003078-3f3d703010e1`
Grouped report: `Docs/researches/groups/group-003078-3f3d703010e1_research.md`

## `sources/bpf-next/drivers/platform/wmi/tests/Makefile`
- Purpose: build rules for the WMI KUnit suites.
- Important entries: `wmi_marshalling_kunit.o` and `wmi_string_kunit.o` are each controlled by their respective Kconfig symbols.
- Integration role: plugs test objects into the `drivers/platform/wmi/tests` subtree.
- Risks: none.
- Study notes: matches the helper split in production code exactly: marshalling vs string conversion.
