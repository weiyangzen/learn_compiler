# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-build.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-build.sh`
- Purpose: builds a KVM-bootable kernel for a torture scenario.
- Important symbols: appends initrd/virtio config, calls `configinit.sh`, then parallel `make`; rejects builds with compile/link errors or RCU-related warnings.
- Dependencies/integration: consumes `TORTURE_*` environment knobs and writes logs into the scenario result dir.
- Risks/study notes: warning scan is broad enough to treat some warnings as fatal; build success is coupled to initrd generation and virtio availability.
