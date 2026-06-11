# Research: sources/elfutils/tests/run-readelf-variant.sh

Source group: `group-004729-190f083f56a5`
Grouped report: `Docs/researches/groups/group-004729-190f083f56a5_research.md`

## `sources/elfutils/tests/run-readelf-variant.sh`
Purpose: validates DWARF expression-location decoding for an Ada variant-record `byte_size`. Key configuration: dumps `--debug-dump=info`, greps around `byte_size` and `exprloc`, then diffs the extracted fragment showing ops like `push_object_address`, `deref_size`, `call4`, `plus_uconst`, `and`. Dependencies are `readelf`, `grep`, `diff`, and `testfile-ada-variant`. Integration role: targeted regression for non-constant `byte_size` attribute handling. Risk/study note: this is intentionally narrow and will miss unrelated DWARF breakage, but it is strong for expression decoding.
