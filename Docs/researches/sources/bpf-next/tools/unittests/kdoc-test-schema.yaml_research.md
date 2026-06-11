# Research: sources/bpf-next/tools/unittests/kdoc-test-schema.yaml

Source group: `group-004679-6eb209e02bd8`
Grouped report: `Docs/researches/groups/group-004679-6eb209e02bd8_research.md`

## `sources/bpf-next/tools/unittests/kdoc-test-schema.yaml`
- Purpose: YAML/JSON-schema-style definition for kernel-doc dynamic test files.
- Important symbols/config: top-level `tests` is an array with required `name`, `fname`, and `expected`; each expected item may include `kdoc_item`, `rst`, and `man`; `kdoc_item` models parser output fields such as `name`, `type`, line numbers, sections, parameters, and `other_stuff`.
- Dependencies/integration: consumed by Python schema-validation tests and by humans authoring `kdoc-test.yaml`; schema target is draft-07 JSON Schema.
- Risks/study notes: the file uses YAML syntax and a simplified schema shape; `tests` uses `properties` where JSON Schema would usually expect `items` for array elements, so validation behavior depends on `jsonschema` interpreting this structure as authored.
