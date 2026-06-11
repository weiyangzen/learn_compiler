# Research: sources/bpf-next/tools/testing/selftests/powerpc/eeh/eeh-basic.sh

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/eeh/eeh-basic.sh`
Purpose: enumerate breakable PCI devices, inject EEH errors one by one, and verify recovery plus stable `lspci` output. Important flow is `eeh_test_prep`, candidate enumeration with `eeh_can_break`, and per-device `eeh_one_dev` execution. Integration relies entirely on `eeh-functions.sh` and debugfs/sysfs interfaces; risks are destructive hardware interaction and environment dependence.
