# Research: sources/elfutils/tests/run-funcretval.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-funcretval.sh`
Purpose: regression test for the `tests/funcretval` helper on AArch64 return-value ABI decoding. It validates how libdw/libebl-backed logic classifies scalar, aggregate, HFA/HVA, vector, and complex return locations.

Important symbols/configuration: `testfiles funcretval_test_aarch64`; `testrun_compare ${abs_top_builddir}/tests/funcretval -e ...`; comments document the fixture build flags, including `-DAARCH64_BUG_1032854`, which intentionally removes `fun_vec_double_8`.

Dependencies/integration: depends on `test-subr.sh`, the built `funcretval` test binary, and a precompiled arch-specific fixture. Integration role is ABI conformance coverage for return-location decoding, not generic DWARF parsing.

Risks/study notes: the expected output is architecture- and compiler-build-sensitive; any ABI rule change or fixture rebuild drift will break the giant golden block. The `{0x50,0}`, `{0x70,0}`, `{0x90,0x40}`, `{0x93,size}` tuples are the key encoded location forms to study.
