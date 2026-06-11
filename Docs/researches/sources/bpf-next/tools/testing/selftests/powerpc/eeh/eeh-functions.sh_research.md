# Research: sources/bpf-next/tools/testing/selftests/powerpc/eeh/eeh-functions.sh

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/eeh/eeh-functions.sh`
Purpose: shared shell library for EEH capability checks, device filtering, error injection, recovery polling, and SR-IOV VF management. Important functions are `pe_ok`, `eeh_test_prep`, `eeh_can_break`, `eeh_one_dev`, `eeh_enable_vfs`, and `eeh_disable_vfs`, with `KSELFTESTS_SKIP=4` for skip signaling. Integration is strong with debugfs/sysfs and PCI topology; study notes are that this script intentionally mutates platform state and contains several hardware/driver-specific exclusions to avoid destabilizing the host.
