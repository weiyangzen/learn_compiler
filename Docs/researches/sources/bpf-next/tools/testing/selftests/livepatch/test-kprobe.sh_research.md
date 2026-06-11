# Research: sources/bpf-next/tools/testing/selftests/livepatch/test-kprobe.sh

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/livepatch/test-kprobe.sh`
- Purpose: tests livepatch interaction with a kprobed target function, especially the IPMODIFY conflict when a post-handler is installed.
- Key symbols: runtime guard `grep -q kprobe_ftrace_ops /proc/kallsyms`; module param `has_post_handler`.
- Dependencies: kprobes-on-ftrace support, `functions.sh`, `test_klp_kprobe`, `test_klp_livepatch`.
- Integration role: covers a concrete interoperability edge case between livepatch and kprobes registration rules.
- Risks/study notes: script skips entirely when kernel lacks the expected symbol/configuration.
