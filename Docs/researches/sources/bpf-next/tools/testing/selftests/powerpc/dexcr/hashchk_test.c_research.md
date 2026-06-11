# Research: sources/bpf-next/tools/testing/selftests/powerpc/dexcr/hashchk_test.c

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/dexcr/hashchk_test.c`
Purpose: validate hash instruction behavior under DEXCR[NPHIE], including signal delivery, key randomization across exec, and key sharing across fork/clone. Important pieces are `require_nphie()`, `hashchk_handler`, `fill_hash_values()`, `count_hash_values_matches()`, and the self-reexec child used to export hash outputs via a pipe. Integration depends on `dexcr.c` hash helpers and raw signal behavior; study notes are that this is both an instruction test and a process-key-lifecycle test.
