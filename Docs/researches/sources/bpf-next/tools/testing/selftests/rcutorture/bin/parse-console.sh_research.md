# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/parse-console.sh

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/parse-console.sh`
Purpose: post-processes an `rcutorture` console log, classifying hard failures, sequence anomalies, assertion-style badness, and optional extracted ftrace output. It is a report generator and gatekeeper for downstream result directories.

Important symbols/configuration: `TORTURE_SUITE` changes behavior by skipping “proper termination” checks for `rcuscale` and `refscale`; exit codes distinguish failure classes (`1` unreadable file, `2` warning with success, `3` hotplug failure case). It builds `$file.diags` and `$file.ftrace`, and uses temp files `$T.seq` and `$T.diags`.

Dependencies/integration: sources external `functions.sh` and invokes `console-badness.sh`; relies on helpers like `print_warning`, `print_bug`, and `extract_ftrace_from_console`. It is clearly intended as a leaf analysis step in the larger `kvm.sh`/`torture.sh` pipeline.

Risks: heavy text parsing assumes stable kernel log formats (`ver:`, `SUCCESS`, `FAILURE`, `!!!`, lockdep banners). There is a likely bug where `n_lockdep` is computed but `n_badness` is appended as the lockdep count.

Study notes: the most subtle logic is the `awk` block that detects non-monotonic torture version numbers and treats repeated terminal values as “GP HANG”. Also note that diagnostics from sibling `*.diags` files are concatenated, so this script aggregates rather than owns all findings.
