# Research: sources/elfutils/tests/run-varlocs.sh

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/run-varlocs.sh`
Purpose: the main golden-output suite for DWARF variable location decoding, covering `DW_OP_GNU_const_type`, `implicit_value`, `entry_value`, `GNU_parameter_ref`, `GNU_implicit_pointer`, multi-CU DWARF5, split DWARF4/5, `addrx/constx`, and DWP. Important symbols are the exact expression renderings emitted by `tests/varlocs` under `-e`, `--debug`, and `--exprlocs`; comments document how several fixtures were built. Integration role is deep libdw expression-decoder coverage; risk is extreme brittleness to formatting or opcode-rendering changes, but that brittleness is intentional.
