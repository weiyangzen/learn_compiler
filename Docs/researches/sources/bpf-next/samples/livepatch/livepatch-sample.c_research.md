# Research: sources/bpf-next/samples/livepatch/livepatch-sample.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/livepatch/livepatch-sample.c`
- Purpose: basic livepatch example that replaces `cmdline_proc_show` output.
- Key symbols: replacement function `livepatch_cmdline_proc_show()` prints `"this has been live patched"`; `funcs[]` maps old to new; `patch` is enabled in init with `klp_enable_patch()`.
- Dependencies/integration: vmlinux-only livepatch using the standard `klp_patch` descriptor.
- Risks/study notes: simplest file here for understanding livepatch descriptor structure and sysfs enable/disable flow.
