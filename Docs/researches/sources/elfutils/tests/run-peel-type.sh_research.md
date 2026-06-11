# Research: sources/elfutils/tests/run-peel-type.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-peel-type.sh`
Purpose: checks `peel_type` behavior for reducing typedef/qualified/composite types to underlying raw DWARF tags.

Important symbols/configuration: runs `peel_type -e` on three object fixtures; expected output maps names like `c`, `v`, `sa`, `d3d`, `f`, `b` to raw tags such as `base_type`, `pointer_type`, `array_type`, `structure_type`.

Dependencies/integration: depends on `peel_type` and three size/type fixtures. Integration role is type-unwrapping regression coverage.

Risks/study notes: output is intentionally compact; meaning comes from the fixture generator referenced in comments. `testfile-sizes3.o` adds extra coverage for nested arrays and more primitive types.
