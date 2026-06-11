# Research: sources/bpf-next/tools/testing/selftests/mm/ksm_functional_tests.c

Source group: `group-004634-e29cf9a6867a`
Grouped report: `Docs/researches/groups/group-004634-e29cf9a6867a_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/ksm_functional_tests.c`
- Purpose: functional KSM test suite covering merge/unmerge, zero-page accounting, discarded pages, UFFD-WP interaction, `prctl(PR_SET/GET_MEMORY_MERGE)`, inheritance across fork/exec, `PROT_NONE`, and per-process KSM counters.
- Important symbols/config: `mmap_and_merge_range()` is the core test primitive; merge modes are `PRCTL`, `MADVISE`, or none; `range_maps_duplicates()` uses pagemap PFNs to infer merging; tests also manipulate ksmd run state and scan frequency through sysfs.
- Dependencies: `kselftest.h`, `vm_util.h`, pagemap access, `/sys/kernel/mm/ksm/*`, `/proc/self/ksm_*`, `/proc/self/mem`, optional `userfaultfd` write-protect support.
- Integration role: user-space validation for both memory advice API and process-level KSM control API, including counters exported through procfs.
- Risks: depends on privileged or enabled pagemap/KSM interfaces; dedup detection is heuristic (“same PFN twice”); tests that stop/start ksmd or change scanning parameters affect global state.
- Study notes: the strongest organizing idea is “establish merged range, perturb it, then prove unmerge/counter semantics”; fork/exec tests specifically validate inheritance of the process-wide KSM opt-in flag, not inherited merged-page counts.
