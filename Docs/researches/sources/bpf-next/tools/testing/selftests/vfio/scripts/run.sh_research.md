# Research: sources/bpf-next/tools/testing/selftests/vfio/scripts/run.sh

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/scripts/run.sh`
Purpose: helper to invoke a command with all prepared device BDFs appended. Important flow: read `${DEVICES_DIR}`, skip with exit code `4` if empty, otherwise execute `"$@" ${device_bdfs}`. Integration role: lets tests consume the device list produced by `setup.sh` without re-specifying BDFs manually. Risks/study notes: `device_bdfs=$(ls ...)` depends on shell word splitting; safe enough for BDF names but not general-purpose.
