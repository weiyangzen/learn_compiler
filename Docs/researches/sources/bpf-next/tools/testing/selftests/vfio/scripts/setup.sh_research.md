# Research: sources/bpf-next/tools/testing/selftests/vfio/scripts/setup.sh

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/scripts/setup.sh`
Purpose: prepare PCI devices for VFIO selftests by rebinding them to `vfio-pci` and recording original state. Important flow: validate each BDF, create `${DEVICES_DIR}/${device_bdf}`, store/zero `sriov_numvfs`, unbind current driver, set `driver_override` to `vfio-pci`, and bind to `vfio-pci`. Integration role: prerequisite environment mutator for running the VFIO hardware tests safely and reversibly. Risks/study notes: changes live driver binding and SR-IOV state, so interruption between setup and cleanup can leave devices detached until restored.
