# Research: sources/bpf-next/drivers/char/tpm/tpm-dev-common.c

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm-dev-common.c`
- Shared read/write/poll implementation for TPM character devices, including async nonblocking transmission and user-read timeout handling.
- Key symbols: `tpm_dev_transmit()`, `tpm_common_open/read/write/poll/release()`, `tpm_dev_async_work()`, `tpm_timeout_work()`, and module-global `tpm_dev_wq`.
- Dependencies: `tpm_try_get_ops()/tpm_put_ops()`, `tpm_transmit()`, TPM2 space management (`tpm2_prepare_space()/commit_space()/flush_space()`), timers, workqueues, and `struct file_priv` from `tpm-dev.h`.
- Integration role: shared by raw `/dev/tpmX` and, elsewhere in the subsystem, resource-manager style interfaces using `tpm_space`.
- Risks/study notes: nonblocking writes queue work and report command errors on the subsequent read path; the deprecated 120-second user read timeout zeroes buffered responses asynchronously.
