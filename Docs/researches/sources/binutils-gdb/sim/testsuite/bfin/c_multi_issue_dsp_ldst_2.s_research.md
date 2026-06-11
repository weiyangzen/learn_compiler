# Research: sources/binutils-gdb/sim/testsuite/bfin/c_multi_issue_dsp_ldst_2.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_multi_issue_dsp_ldst_2.s`
Another multi-issue DSP test, but using byte loads `B [ Pn ++ ] (X)` alongside parallel stores and MACs. This specifically adds sign-extension behavior for byte loads to the already complex issue/ordering matrix. Integration role is strong coverage for byte-load decode, sign extension, and parallel pipeline interactions.
