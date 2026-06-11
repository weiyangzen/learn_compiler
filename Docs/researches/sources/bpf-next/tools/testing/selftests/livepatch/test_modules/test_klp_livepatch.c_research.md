# Research: sources/bpf-next/tools/testing/selftests/livepatch/test_modules/test_klp_livepatch.c

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/livepatch/test_modules/test_klp_livepatch.c`
- Purpose: canonical simple livepatch module replacing `cmdline_proc_show`.
- Key symbols: `livepatch_cmdline_proc_show`, `funcs[]`, `objs[]`, `patch`, `klp_enable_patch(&patch)`.
- Dependencies: livepatch API and `seq_file`.
- Integration role: primary patch artifact for core/ftrace/sysfs/kprobe tests.
- Risks/study notes: minimal implementation makes it a good baseline reference for livepatch module structure.
