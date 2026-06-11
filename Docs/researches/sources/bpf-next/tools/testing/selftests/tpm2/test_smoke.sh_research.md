# Research: sources/bpf-next/tools/testing/selftests/tpm2/test_smoke.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/tpm2/test_smoke.sh`
Purpose: wrapper for TPM2 smoke tests, additionally verifying `tpm_version_major == 2`. Important symbols: `/sys/class/tpm/tpm0/tpm_version_major` gate and `tpm2_tests.SmokeTest`. Integration role: ensures the richer TPM2 protocol tests are only run on TPM 2.0 hardware. Risk: shell-only skip logic means failures before Python invocation are coarse-grained.
