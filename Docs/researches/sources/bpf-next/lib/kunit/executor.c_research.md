# Research: sources/bpf-next/lib/kunit/executor.c

Source group: `group-003975-9a06bab82bd1`
Grouped report: `Docs/researches/groups/group-003975-9a06bab82bd1_research.md`

## `sources/bpf-next/lib/kunit/executor.c`
- Purpose: boot/module-parameter-driven KUnit suite selection, filtering, listing, execution, and optional shutdown.
- Important symbols/config: module params `action`, `autorun`, `filter_glob`, `filter`, `filter_action`; suite discovery via linker section symbols; helpers `kunit_filter_suites`, `kunit_exec_run_tests`, `kunit_exec_list_tests`, `kunit_merge_suite_sets`, `kunit_run_all_tests`.
- Dependencies: KUnit attributes/filtering, glob matching, module params, reboot/poweroff APIs.
- Integration role: orchestrator between statically registered suites and actual runtime behavior.
- Risks: filtering allocates copied suite/test-case arrays and sometimes mutates/owns those copies, so cleanup path is delicate. `action=list*` bypasses execution. Built-in init suites are merged and marked `is_init` dynamically.
- Study notes: filter-glob splits on the first `.` into suite-vs-test glob; attribute filtering is applied after glob filtering.
