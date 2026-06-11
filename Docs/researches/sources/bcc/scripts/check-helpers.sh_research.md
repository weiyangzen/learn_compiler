# Research: sources/bcc/scripts/check-helpers.sh

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/scripts/check-helpers.sh`
Consistency checker across multiple helper-definition sources. It extracts helper names from `src/cc/libbpf.c`, `docs/kernel-versions.md`, `src/cc/compat/linux/bpf.h`, `virtual_bpf.h`, and `src/cc/export/helpers.h`, diffs the sorted sets, and increments `ret` on mismatch. Dependencies are GNU `grep -P`, `diff`, and the exact textual formats of those files. Integration-wise it guards ABI/documentation sync for BPF helper declarations; risk is regex brittleness and false negatives/positives if file formats evolve.
