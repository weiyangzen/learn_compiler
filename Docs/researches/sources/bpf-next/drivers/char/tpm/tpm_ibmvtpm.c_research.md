# Research: sources/bpf-next/drivers/char/tpm/tpm_ibmvtpm.c

Source group: `group-001089-b3689be9da4c`
Grouped report: `Docs/researches/groups/group-001089-b3689be9da4c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_ibmvtpm.c`
Purpose: IBM virtual TPM transport for pSeries VIO/CRQ, moving TPM command buffers through hypervisor CRQs and DMA-mapped RTCE buffers. Important symbols: CRQ builders `ibmvtpm_send_crq*()`, async request/response flow in `tpm_ibmvtpm_send()` / `tpm_ibmvtpm_recv()`, initialization helpers (`ibmvtpm_crq_send_init`, `_get_version`, `_get_rtce_size`), and interrupt-driven CRQ processing. Dependencies/integration: tightly coupled to Power hypervisor calls (`plpar_hcall_norets`), VIO IRQs, DMA mapping, and `tpm_ibmvtpm.h` protocol constants. Risks/study notes: async state (`tpm_processing_cmd`, `res_len`, shared RTCE buffer) is easy to race; probe and resume depend on CRQ reinitialization; returning `0` instead of an error when `rtce_buf` is absent in send/recv looks suspicious.
