# Research: sources/bpf-next/tools/testing/selftests/drivers/net/virtio_net/Makefile

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/virtio_net/Makefile`
Purpose: build/install manifest for the virtio-net selftests. Important configuration: `TEST_PROGS = basic_features.sh`, `TEST_FILES = virtio_net_common.sh`, and forwarding/net helper includes. Integration role: ensures the common library ships alongside the executable test script. Risks/study notes: no compile targets; runtime shell dependencies dominate.
