# Research: sources/bpf-next/tools/testing/selftests/cpufreq/main.sh

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/cpufreq/main.sh`
Purpose: primary entrypoint for cpufreq shell selftests, handling environment checks, argument parsing, test dispatch, output capture, and KTAP reporting. Important symbols/config: `FUNC` selector, `OUTFILE`, `prerequisite()`, `parse_arguments()`, `do_test()`, `clear_dumps()`, `dmesg_dumps()`, and KTAP helpers from `../kselftest/ktap_helpers.sh`. Dependencies: helper scripts (`cpu.sh`, `cpufreq.sh`, `governor.sh`, `module.sh`, `special-tests.sh`), root, sysfs cpufreq presence, and optionally module names for `modtest`. Integration role: orchestrates the entire cpufreq suite and emits one KTAP test point representing the requested mode. Risks: many variable tests are unquoted; `-t` error message says “Invalid [-f] function type”; module mode allows platform-altering insmod/rmmod actions. Study notes: the suite records both cpufreq-filtered and full `dmesg` after execution for debugging.
