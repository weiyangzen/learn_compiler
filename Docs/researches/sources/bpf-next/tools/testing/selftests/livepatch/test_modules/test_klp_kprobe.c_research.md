# Research: sources/bpf-next/tools/testing/selftests/livepatch/test_modules/test_klp_kprobe.c

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/livepatch/test_modules/test_klp_kprobe.c`
- Purpose: kprobe module targeting `cmdline_proc_show`, optionally with a post-handler.
- Key symbols: module param `has_post_handler`; global `struct kprobe kp`; `register_kprobe()` / `unregister_kprobe()`.
- Dependencies: kprobes API.
- Integration role: creates the registration conflict tested by `test-kprobe.sh`.
- Risks/study notes: the presence of a post-handler is the crucial distinction because it changes whether the livepatch ftrace/IPMODIFY registration can coexist.
