# Research: sources/elfutils/tests/run-nvidia-extended-linemap-readelf.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-nvidia-extended-linemap-readelf.sh`
Purpose: textual verification of `readelf --debug-dump=line` on the same NVIDIA extended line-map fixture.

Important symbols/configuration: expected output includes line-table header, directory/file tables, standard opcodes, and producer-specific `extended opcode 144: set inlined context ...`.

Dependencies/integration: depends on `src/readelf` and the CUDA fixture. It complements the libdw-side test by checking raw decode/display of the custom line-program extensions.

Risks/study notes: this is specialized compatibility coverage, not generic DWARF behavior. The extended opcode 144 interpretation is the most important detail.
