# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/attach_probe.c

Source group: `group-004578-bd51568a608a`
Grouped report: `Docs/researches/groups/group-004578-bd51568a608a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/attach_probe.c`
- Purpose: broad attach-path regression suite for kprobe/kretprobe/uprobe/uretprobe behavior, covering manual attach APIs, auto-attach, name/address targeting, sleepable variants, ref_ctr handling, duplicate symbols, and long event names.
- Important symbols: `test_attach_probe_manual()`, `test_attach_kprobe_by_addr()`, `test_attach_probe_dup_sym()`, `test_attach_probe_auto()`, `test_uprobe_ref_ctr()`, `test_kprobe_sleepable()`, `test_uprobe_sleepable()`, and top-level `test_attach_probe()`. The `trigger_func*()` stubs are local uprobe targets. `uprobe_ref_ctr` in `.probes` emulates a USDT semaphore/refcount.
- Dependencies/config: relies on libbpf attach option structs (`bpf_kprobe_opts`, `bpf_uprobe_opts`, `bpf_test_run_opts`), selftest helpers like `get_uprobe_offset()`, `load_kallsyms()`, `ksym_get_addr()`, and multiple generated skeletons. Some coverage is gated by `__x86_64__`; duplicate-symbol tests assume `bpf_testmod` availability.
- Integration role: validates both skeleton-managed links and raw `bpf_program__attach_*` APIs, including error paths such as rejecting legacy address-based kprobes and failing sleepable kprobes. It also checks link cleanup by asserting `uprobe_ref_ctr == 0` after destroy.
- Risks/study notes: many assertions encode ABI expectations of libbpf/kernel attach semantics, so failures can indicate either API regressions or environment gaps. Long-name tests target event-name truncation/path handling. The `freplace` subtest specifically exercises forbidden replacement on a kprobe context-writing program.
