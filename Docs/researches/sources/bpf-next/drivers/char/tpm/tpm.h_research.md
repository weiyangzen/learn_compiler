# Research: sources/bpf-next/drivers/char/tpm/tpm.h

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm.h`
- Main internal TPM subsystem header for this directory: constants, capability structures, internal APIs, and cross-file declarations.
- Important content: buffer/device limits (`TPM_BUFSIZE`, `TPM_NUM_DEVICES`, `TPM_MAX_RNG_DATA`), TPM1 capability structs/unions, timeout helper `tpm_msleep()`, and prototypes for TPM1/TPM2/eventlog/space/session helpers.
- Dependencies: public Linux TPM headers plus optional x86 CPU info and ACPI-specific PPI hooks.
- Integration role: shared backbone across virtually every file in this subset.
- Study note: this header shows the subsystem split clearly: transport/chip lifecycle, TPM1 commands, TPM2 commands/spaces/sessions, eventlog, and char-device plumbing.
