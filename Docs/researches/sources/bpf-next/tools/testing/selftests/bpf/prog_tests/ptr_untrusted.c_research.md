# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/ptr_untrusted.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/ptr_untrusted.c`
- Purpose: checks propagation/use of untrusted pointer-derived data across LSM and raw tracepoint programs.
- Key symbols/config: attaches `lsm_run` first, then `raw_tp_run` to `sched_switch`; BPF side apparently copies the tracepoint name into `skel->bss->tp_name`, which is compared to `"sched_switch"`.
- Dependencies/integration: `test_ptr_untrusted.skel.h`, LSM attach support, raw tracepoint attach.
- Risks/study notes: the ordering of attachments matters because the raw tracepoint is expected to trigger the LSM path; minimal host-side assertions leave semantics mostly in BPF.
