# Research: sources/bpf-next/drivers/char/tpm/eventlog/tpm1.c

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/eventlog/tpm1.c`
- Implements seq-file iteration and rendering for TPM1/TCPA event logs, both binary passthrough and human-readable ASCII.
- Key symbols: `tpm1_bios_measurements_start/next/show`, `get_event_name()`, `tcpa_event_type_strings`, and `tcpa_pc_event_id_strings`.
- Dependencies: `struct tcpa_event` layout and endian helpers from `linux/tpm_eventlog.h`; seq-file consumers in `eventlog/common.c`.
- Integration role: supplies `tpm1_ascii_b_measurements_seqops` and `tpm1_binary_b_measurements_seqops` used when the log format is TPM1.2.
- Risks/study notes: parser manually walks variable-length records and treats zero type+size as terminator; boundary checks are present but worth scrutiny because pointer arithmetic happens on opaque firmware data.
