# Research: sources/bpf-next/tools/testing/selftests/vfio/scripts/cleanup.sh

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/scripts/cleanup.sh`
Purpose: restore devices previously prepared for VFIO selftests. Important flow: source `lib.sh`, iterate per-BDF directories under `${DEVICES_DIR}`, unbind `vfio-pci` if recorded, clear `driver_override`, rebind original driver, restore `sriov_numvfs`, and remove bookkeeping directories. Integration role: teardown companion to `setup.sh`, meant to leave sysfs state as it was before testing. Risks/study notes: assumes stored files accurately reflect pre-test state; a stale temp directory could cause mis-restoration.
