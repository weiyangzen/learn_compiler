# Research: sources/bpf-next/tools/testing/selftests/drivers/s390x/uvdevice/test_uvdevice.c

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/s390x/uvdevice/test_uvdevice.c`
Purpose: kselftest-harness validation of `/dev/uv` ioctl argument checking, especially `UVIO_IOCTL_ATT` control block and nested attestation buffer pointers. Important symbols: `uvio_fixture` variants parameterize ioctl command and argument size; `fault_ioctl_arg`, `fault_uvio_arg`, `inval_ioctl_cb`, and `inval_ioctl_cmd` check `EFAULT`, `EINVAL`, and `ENOTTY`; `attest_fixture` plus `att_inval_*` helpers validate nested address/length fields in `struct uvio_attest`. Dependencies: `/dev/uv`, `asm/uvdevice.h`, `mmap(PROT_NONE)` for fault injection, `kselftest_harness.h`. Integration role: ABI robustness test for Ultravisor user API argument validation. Risks/study notes: mostly negative-path coverage; success of the actual attestation operation is not tested here.
