# Research: sources/bpf-next/drivers/char/tpm/tpm-interface.c

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm-interface.c`
- Generic command transport layer sitting above bus drivers: duration calculation, synchronous/asynchronous transmit flow, retry handling, PCR APIs, PM hooks, RNG access, and subsystem init/exit.
- Key symbols: `tpm_transmit()`, `tpm_try_transmit()`, `tpm_transmit_cmd()`, `tpm_pcr_read()`, `tpm_pcr_extend()`, `tpm_get_random()`, `tpm_pm_suspend()/resume()`, and `tpm_init()/tpm_exit()`.
- Dependencies: lower-level `tpm_class_ops` methods supplied by each chip driver, TPM1/TPM2 command helpers, char-device common init, and module parameter `suspend_pcr`.
- Integration role: central execution path for both in-kernel TPM consumers and userspace-mediated command submission.
- Risks/study notes: TPM2 retry/testing semantics are handled here by restoring the saved command header/handles; incorrect buffer mutation by callers would break retries.
