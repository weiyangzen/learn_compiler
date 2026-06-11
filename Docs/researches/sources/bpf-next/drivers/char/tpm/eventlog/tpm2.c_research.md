# Research: sources/bpf-next/drivers/char/tpm/eventlog/tpm2.c

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/eventlog/tpm2.c`
- Implements seq-file iteration for TPM2 “crypto agile” logs, including the special first SpecID event.
- Key symbols: `calc_tpm2_event_size()`, `tpm2_bios_measurements_start/next/show`, and `SEQ_START_TOKEN` handling for the header event.
- Dependencies: `__calc_tpm2_event_size()` and TPM2 event structures from `linux/tpm_eventlog.h`.
- Integration role: supplies `tpm2_binary_b_measurements_seqops` for the binary eventlog file exposed by `eventlog/common.c`.
- Risks/study notes: there is no ASCII renderer here; record walking depends on correct event sizing from untrusted firmware log contents, so size/bounds logic is the main thing to study.
