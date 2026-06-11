# Research: sources/bpf-next/tools/testing/selftests/vfio/scripts/lib.sh

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/scripts/lib.sh`
Purpose: shared bash helpers for VFIO setup/cleanup scripts. Important symbols: `DEVICES_DIR`, `write_to()` with echoed tracing, `get_driver`, `bind`, `unbind`, SR-IOV getters/setters, and driver-override helpers. Integration role: thin sysfs wrapper layer used by `setup.sh`, `cleanup.sh`, and `run.sh`. Risks/study notes: variables and paths are largely unquoted, so unusual whitespace in environment-derived paths would be brittle, though PCI/sysfs names themselves are predictable.
