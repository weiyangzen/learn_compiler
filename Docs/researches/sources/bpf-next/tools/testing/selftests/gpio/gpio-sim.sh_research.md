# Research: sources/bpf-next/tools/testing/selftests/gpio/gpio-sim.sh

Source group: `group-004617-5803f7c41d8a`
Grouped report: `Docs/researches/groups/group-004617-5803f7c41d8a_research.md`

## `sources/bpf-next/tools/testing/selftests/gpio/gpio-sim.sh`
- Purpose: kselftest for `gpio-sim`, covering configfs chip/bank/line modeling, metadata export, immutability while live, line hogging, sysfs pull control, and basic functional behavior.
- Important symbols/config: configfs helpers around `create_chip/create_bank/set_label/set_num_lines/set_line_name`, cdev metadata helpers, and sysfs path synthesis for `sim_gpio*/pull` and `value`.
- Integration/risk/study: this script is foundational for other GPIO selftests because `gpio-aggregator.sh` uses `gpio-sim` as a backend. It validates both configfs control plane and runtime behavior; like the other shell tests it relies on fixed sleeps and exact sysfs naming.
