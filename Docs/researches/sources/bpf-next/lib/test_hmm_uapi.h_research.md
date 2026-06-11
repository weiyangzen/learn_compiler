# Research: sources/bpf-next/lib/test_hmm_uapi.h

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_hmm_uapi.h`
- Purpose: userspace-visible ioctl contract for the HMM dmirror test driver.
- Important symbols: `struct hmm_dmirror_cmd`, ioctl numbers `HMM_DMIRROR_READ` through `HMM_DMIRROR_FLAGS`, flag `HMM_DMIRROR_FLAG_FAIL_ALLOC`, permission/status enums `HMM_DMIRROR_PROT_*`, memory type enums `HMM_DMIRROR_MEMORY_DEVICE_*`.
- Dependencies/config: standard `_IOWR` ioctl encoding, Linux types.
- Integration role: shared ABI between userspace selftests and `test_hmm.c`.
- Risks/study notes: `npages` is reused as payload for `HMM_DMIRROR_FLAGS`; snapshot results are per-page bytes stored at `cmd.ptr`, not copied into the struct.
