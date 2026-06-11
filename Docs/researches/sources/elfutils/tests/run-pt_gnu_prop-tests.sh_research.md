# Research: sources/elfutils/tests/run-pt_gnu_prop-tests.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-pt_gnu_prop-tests.sh`
Purpose: validates `readelf -ln` and `elflint --gnu` handling of `PT_GNU_PROPERTY` and GNU property notes on x86 and x86-32.

Important symbols/configuration: fixtures `testfile_pt_gnu_prop` and `testfile_pt_gnu_prop32`; expected output includes `GNU_PROPERTY` program header and decoded `X86 FEATURE_1_AND: ... IBT SHSTK`.

Dependencies/integration: depends on `src/readelf`, `src/elflint`, and two stripped binaries. Integration role is ELF program-header and note decoding coverage for CET-related GNU properties.

Risks/study notes: property decoding is toolchain-sensitive. This is ABI/binary-tooling focused because PT_GNU_PROPERTY affects loader/security semantics.
