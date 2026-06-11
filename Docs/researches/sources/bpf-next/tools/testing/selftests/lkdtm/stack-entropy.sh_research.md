# Research: sources/bpf-next/tools/testing/selftests/lkdtm/stack-entropy.sh

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/lkdtm/stack-entropy.sh`
Purpose: empirically estimate kernel stack randomization entropy via repeated `REPORT_STACK` LKDTM triggers.

Important symbols/configuration: default `samples=1000`; follows `dmesg` continuously, repeatedly writes `REPORT_STACK`, then post-processes offsets and reports entropy as bit width of unique observed values.

Dependencies: LKDTM debugfs trigger, `dmesg --follow`, `tac`, `grep`, `awk`, `sort`, `uniq`, `bc`.

Integration role: specialized quantitative LKDTM test rather than string-match regression.

Risks: output parsing depends on exact kernel log phrasing (`Starting stack offset`, `Stack offset`); sample volume can stress log buffer; heuristic threshold is fixed at 5 bits.

Study notes: entropy calculation is `wc -L` of binary representation of unique-count, so it is effectively `ceil(log2(unique_offsets+1))`-style, not a full statistical estimate.
