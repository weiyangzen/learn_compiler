# Research: sources/bpf-next/tools/testing/selftests/gpio/gpio-cdev-uaf.sh

Source group: `group-004617-5803f7c41d8a`
Grouped report: `Docs/researches/groups/group-004617-5803f7c41d8a_research.md`

## `sources/bpf-next/tools/testing/selftests/gpio/gpio-cdev-uaf.sh`
- Purpose: shell driver for `gpio-cdev-uaf`, sequencing chip/handle/event/request UAF scenarios and reporting kselftest PASS/SKIP/FAIL.
- Important symbols/config: loads `gpio-sim`, ensures configfs is mounted, then runs the helper with all supported mode/action combinations.
- Integration/risk/study: depends on the compiled helper binary and root-level kernel facilities; unlike `gpio-aggregator.sh`, it does not do its own configfs cleanup because the helper owns lifecycle per run. Timing is minimal here; most semantics live in the C helper.
