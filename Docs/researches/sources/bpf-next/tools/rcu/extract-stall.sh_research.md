# Research: sources/bpf-next/tools/rcu/extract-stall.sh

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/rcu/extract-stall.sh`
A small log-mining shell script that extracts RCU stall warnings from a readable console log, preserving configurable leading/trailing context while stripping carriage returns and filtering `clocksource` noise. The core logic is in `awk`, which maintains a rolling buffer of prior lines and emits blocks when `/detected stall/` matches. Integration is purely pipeline-oriented (`awk | tr | grep`), so it is intended as a post-processing helper for `dmesg` captures. Risk/study note: matching is string-based and narrow, so format changes in kernel stall messages or false positives in unrelated text will change results.
