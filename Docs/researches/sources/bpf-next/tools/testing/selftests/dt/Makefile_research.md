# Research: sources/bpf-next/tools/testing/selftests/dt/Makefile

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/dt/Makefile`
Purpose: build manifest for Devicetree unprobed-device tests, generating a compatible list when Python 3 is available. Important configuration: `TEST_PROGS := test_unprobed_devices.sh`, generated `compatible_list` via `scripts/dtc/dt-extract-compatibles -d $(top_srcdir)`, fallback `no_py3_warning` target otherwise. Integration role: couples the runtime test with a build-time snapshot of all compatibles present in the source tree. Risks/study notes: compatibility of the generated list depends on the checked-out source tree, not the running kernel alone.
