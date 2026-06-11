# Research: sources/elfutils/tests/run-readelf-discr.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-readelf-discr.sh`
Purpose: validates discriminant/variant-part display in Ada DWARF, including signed and modular range cases plus generated `dwarf_procedure` expressions.

Important symbols/configuration: fixtures `testfile-rng.debug` and `testfile-urng.debug`; expected output includes `variant_part`, `variant`, `discr_list`, `discr_value`, and stack-machine expression bodies.

Dependencies/integration: depends on `src/readelf` and two Ada-generated debug files. Integration role is DWARF pretty-printing for Ada variant records and encoded discriminants.

Risks/study notes: specialized language-specific coverage. The nested variant structure and embedded DWARF procedures are the important study areas.
